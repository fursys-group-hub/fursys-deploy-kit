# 프레임워크별 점검 (🔒 보안 + 🚀 배포 요건)

> 엔진이 감지한 프레임워크(`target.framework`)에 **해당하는 섹션만** 읽는다(progressive disclosure).
> 각 프레임워크는 ① 보안 점검 + ② 사내 서버 배포 요건(단일 컨테이너 + Dockerfile 전제)을 함께 다룬다.
> 외부 호스팅(Vercel/Netlify/Streamlit Cloud 등)은 사내 정책상 다루지 않는다 — 언급 금지.

## 목차
1. Next.js (`next`)
2. Spring Boot (`spring`)
3. NestJS (`nest`)
4. React + Vite (`vite`)
5. Streamlit (`streamlit`)
6. FastAPI (`fastapi`)
7. Django (`django`)
8. 공통 — Dockerfile 점검 (모든 프레임워크 공통)
9. Flask (엔진은 `unknown`/Python 으로 감지 — Python 앱이면 함께 본다)
10. Firebase / 외부 PaaS 의존 (사내 부적합 — 차단) · **10-2. Supabase — DB 는 Postgres 접속만(키 방식 차단) · Storage 는 키 방식 정상**
11. Express / 일반 Node 백엔드 (`express`/`node`)

> **엔진 0토큰 탐지와의 연계(라운드5):** 아래 보안 점검 중 일부는 이제 `fdh-engine` 이 결정적으로 잡아 `_engine.json` finding 으로 올린다 — 중복으로 다시 finding 을 만들지 말고(엔진이 정본), 엔진이 못 잡은 결만 LLM 으로 더한다.
> - `VITE_*`/`NEXT_PUBLIC_*`/`REACT_APP_*` 에 시크릿(이름이 SECRET/API_KEY/TOKEN/PASSWORD/PRIVATE_KEY, 또는 값이 AWS키·PEM·sk-·JWT) → 엔진 **치명**(`Secret in Build-time Variable`). 빌드 번들 노출.
> - 시크릿 env 폴백 하드코딩(`process.env.SESSION_SECRET || "dev-..."`, `os.environ.get("SECRET_KEY","...")`) → 엔진 **높음**(`Hardcoded Secret Fallback`).
> - 개인 계정 식별자 하드코딩(`USERNAME="firstname_lastname"`/이메일) → 엔진 **높음**(`Hardcoded Personal Account`). 공용/서비스 계정(admin/postgres 등)은 미탐(정상).
> - 업무 데이터 파일 git 커밋(`*.xlsx`/`*.db`/`*.csv` 등) → 엔진 **높음**(`Data File in Git`).
> - 클라우드 서비스계정 키(JSON, `"type":"service_account"`+`private_key`) git 커밋 → 엔진 **치명**(`Service Account Key in Git`).

---

## 1. Next.js (`next`)

### ① 보안 점검
- `NEXT_PUBLIC_*` 에 시크릿이 들어갔는지(가장 흔한 실수 — 클라이언트 번들에 박힘).
- `next.config.mjs` 의 `rewrites()`/proxy 대상이 사내망인지.
- `middleware.ts` 가 모든 보호 라우트를 매칭하는지(인증 우회 경로 없는지).
- `dangerouslySetInnerHTML` + 사용자 입력 조합(XSS).
- `localStorage`/`sessionStorage` 에 access_token 저장 시 XSS 노출 위험 인지.
- Server Action 에서 인증 확인 누락 없는지.

### ② 사내 서버 배포 요건
- `NEXT_PUBLIC_*` 는 **빌드 시 포함되는 값** → 배포 시 "빌드 포함(build)" 으로 넣어야 번들에 들어간다. 비밀은 절대 금지.
- `output: 'standalone'` 권장(이미지 경량화, Dockerfile 멀티스테이지와 궁합 좋음).
- 실제 포트(보통 3000)와 Dockerfile `EXPOSE` 가 일치해야 한다.
- 시작 방법: `next start`(또는 standalone `node server.js`)가 Dockerfile `CMD` 로 명시됐는지.

#### ②-1. Dockerfile 생성·점검 시 반드시 지킬 2가지 (자주 깨지는 함정)
> Dockerfile 은 고정 템플릿이 아니라 생성 시마다 작성된다. 아래 둘은 검토에서 빌드를 돌리지 않아(정적 점검) **놓치기 쉬우니 코드로 확인**한다.

1. **`npm ci` 가 production 모드로 돌면 devDependencies 가 스킵된다 — Coolify 가 빌드에 `NODE_ENV=production` 을 주입한다(핵심).**
   - create-next-app 은 `tailwindcss`·`@tailwindcss/postcss`·`typescript` 등 **빌드에 꼭 필요한 도구를 `devDependencies`** 에 둔다.
   - **사내 Coolify 는 빌드 시 `NODE_ENV=production` 을 주입한다.** 그래서 Dockerfile 이 NODE_ENV 를 명시하지 않아도 `npm ci` 가 **devDependencies 를 건너뛰어**(설치 패키지 수 급감) `npm run build` 가 `Cannot find module '@tailwindcss/postcss'` 류로 실패한다. → **"Dockerfile 에 안 넣었으니 괜찮다"는 오판이다. 주입은 외부에서 온다.**
   - **해결: `npm ci` 가 도는 스테이지(보통 `deps`)에 `npm ci` 직전 `ENV NODE_ENV=development` 를 명시해 주입값을 덮어쓰거나, `RUN npm ci --include=dev` 를 쓴다.** (`next build` 는 NODE_ENV 와 무관하게 production 번들을 만들고, standalone 출력이라 devDependencies 는 최종 이미지에 안 들어간다.) `NODE_ENV=production` 은 **`runner` 스테이지에서만** 둔다.
   - 점검: **설치 스테이지에 devDeps 보장 장치(`ENV NODE_ENV=development` 또는 `npm ci --include=dev`)가 있는지** 확인 — 없으면 **높음**(Coolify 주입으로 스킵 → 빌드 실패). `npm ci --omit=dev`/`--production` 이 보이면 즉시 **높음**.
   ```bash
   # 설치 스테이지에 devDeps 보장 장치가 있는가(없으면 위험)
   grep -qE 'ENV +NODE_ENV=development|npm ci .*--include=dev' Dockerfile \
     || echo "WARN: devDeps 보장 override 없음 → Coolify 의 NODE_ENV=production 주입 시 빌드 실패 위험"
   # production 설치 옵션이 박혀 있는가(있으면 위험)
   grep -nE 'npm (ci|install).*(--omit=dev|--production)' Dockerfile && echo "WARN: production 설치 옵션 발견"
   ```

2. **`NEXT_PUBLIC_*` 는 `builder` 스테이지에 `ARG` 로 선언하고 `ENV` 로 노출한 뒤 `npm run build` 해야 한다.**
   - Coolify(중앙 배포 시스템)는 `NEXT_PUBLIC_*`(build 클래스)를 `--build-arg` 로 넘기지만, Dockerfile 에 **`ARG <이름>` 선언이 없으면 그 값은 무시**된다.
   - 그러면 `npm run build` 시점에 해당 값이 **`undefined` 로 클라이언트 번들에 인라인**되어, 빌드는 통과해도 **배포 후 브라우저에서 깨진다**(런타임 오류 — 정적 점검으로 못 잡음).
   - 점검: 코드가 쓰는 `NEXT_PUBLIC_*` 변수(아래 grep) 각각에 대해 `builder` 스테이지에 `ARG`+`ENV` 가 있는지 확인. 없으면 **높음**.
   ```bash
   # 코드가 참조하는 NEXT_PUBLIC_* 목록 추출 → 각 변수가 Dockerfile builder 에 ARG 로 있는지 대조
   grep -rhoE 'NEXT_PUBLIC_[A-Z0-9_]+' src app 2>/dev/null | sort -u
   grep -nE '^ARG +NEXT_PUBLIC_' Dockerfile
   ```

#### ②-2. 정준(canonical) standalone Dockerfile 골격 (생성·수정 기준)
> **단일 출처 동기화:** 이 골격은 `create-app` 의 `templates/web-next/Dockerfile`(새 프로젝트 생성 시 출하하는 실제 표준)과 **동일하게 유지**한다. 한쪽을 고치면 다른 쪽도 맞춘다(드리프트 금지). base 이미지는 사내 표준 `node:20-alpine`.
> **TODO(create-app 동기화 — 별도 작업):** 아래 builder 의 `RUN mkdir -p /app/public`(ERR-01 예방)은 아직 이 골격에만 반영됐다. `create-app` 의 `templates/web-next/Dockerfile`(외부 패키지)에도 같은 줄과 `public/.gitkeep` 기본 출하를 반영해야 드리프트가 닫힌다(Wave 1 범위 밖).

Dockerfile 을 새로 만들거나 고칠 때 이 골격을 기준으로 한다(②-1 두 함정을 모두 회피한 형태). `NEXT_PUBLIC_*` ARG 줄은 코드가 실제로 쓰는 변수로 채운다(안 쓰면 생략).
```dockerfile
# Stage 1: deps
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
ENV NODE_ENV=development          # Coolify 가 빌드에 주입하는 NODE_ENV=production 덮어쓰기 → devDeps(tailwind 등) 설치 보장
# npm ci 가 아니라 npm install: Windows 개발 PC 에서 만든 package-lock.json 은 linux-musl 전용
# 선택적 네이티브 의존성(@emnapi 등)을 누락해, lock 완전일치를 요구하는 npm ci 가 컨테이너(node:20-alpine)
# 에서 깨진다. npm install 은 플랫폼에 맞게 보충한다.
RUN npm install --no-audit --no-fund

# Stage 2: builder
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
# 코드가 쓰는 NEXT_PUBLIC_* 마다 ARG+ENV (없으면 build-arg 가 무시되어 undefined 로 인라인):
#   ARG NEXT_PUBLIC_API_BASE_URL
#   ENV NEXT_PUBLIC_API_BASE_URL=$NEXT_PUBLIC_API_BASE_URL
RUN npm run build                # 여기에 ENV NODE_ENV=production 절대 금지
RUN mkdir -p /app/public         # public 폴더가 없어도 runner COPY 가 실패하지 않게 보장(ERR-01 예방)

# Stage 3: runner
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production          # production 은 runner 에서만
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
RUN addgroup --system --gid 1001 nodejs \
 && adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```
- 전제: `next.config.*` 에 `output: 'standalone'`. 없으면 `.next/standalone/server.js` 가 안 생겨 runner `COPY` 가 실패한다.
- 빌더에서 빈 public 보장(위 `RUN mkdir -p /app/public`)으로 `public/` 폴더가 없는 프로젝트여도 runner `COPY` 줄을 그대로 둬도 안전하다. (COPY 줄을 빼는 우회는 더 이상 권장하지 않는다.)

---

## 2. Spring Boot (`spring`)

### ① 보안 점검
- `application-prod.yml` 이 git에 올라가 시크릿이 평문 노출되지 않았는지.
- `application.yml` 에 default 시크릿 값이 박혀 있지 않은지(`${ENV:default}` 의 default에 실값 금지).
- JKS Keystore 경로/비밀번호가 환경변수로 분리됐는지.
- `SecurityConfig` 의 `permitAll()` 광범위 사용 여부.
- CSRF 비활성화 시 JWT 등 대안이 적용됐는지.
- Actuator 노출 범위(`management.endpoints.web.exposure.include` 가 `*` 인지).
- BCrypt 사용 여부(비밀번호 평문 저장 금지).
- `@Value` 로 주입한 시크릿이 로그로 출력되는 코드 없는지.

### ② 사내 서버 배포 요건
- profile 활성화: `SPRING_PROFILES_ACTIVE=prod` 를 실행 설정값으로 주입.
- JKS 파일은 이미지에 포함하거나 영구 저장소에 마운트(경로·비번은 잠금 보관).
- 포트: `server.port` 와 Dockerfile `EXPOSE` 일치 확인. (사내 서버 앞단 TLS를 쓰면 앱은 8080 같은 평문 포트로 떠도 됨 — 포트 일치만 맞으면 됨.)
- 시작 방법: 빌드된 `*.jar` 을 `java -jar` 로 실행하는 `CMD`(또는 ENTRYPOINT) 가 있는지. Gradle 멀티스테이지 빌드 권장.

---

## 3. NestJS (`nest`)

### ① 보안 점검
- `@nestjs/config` `ConfigModule.forRoot()` 사용 + `validationSchema`(Joi/Zod)로 필수 변수 누락 즉시 감지.
- `.env.local`/`.env.development`/`.env.production` 모두 `.gitignore` 포함.
- Prisma `DATABASE_URL` 에 평문 비밀번호 노출 여부 — 변수 분리.
- AWS Bedrock 자격증명을 IAM Role로 대체 가능한지(정적 키 회피).
- 환경변수 직접 접근 대신 `ConfigService` 사용.
- Swagger(`/api-docs`) 운영 노출 시 인증 보호 여부.
- Helmet 적용·CORS origin 화이트리스트 검증. **단, 백엔드가 프론트를 같은 컨테이너에서 same-origin 으로 서빙하면 `app.enableCors(...)` 자체가 불필요** → 제거 권고(경고)·자동제거(deploy-fix `type:"cors-remove-same-origin"`). 확신 판정(단일 서비스 + same-origin 서빙 + 외부 클라이언트 없음)·오탐 가드는 `../deploy-check/references/deploy-readiness.md` §11 / `multiservice-detect.md` §6.
- **세션/JWT 시크릿 폴백 하드코딩 금지: `process.env.SESSION_SECRET || 'dev-secret'`·`?? 'secret'` 처럼 env 가 없을 때 쓰는 비밀 폴백을 코드에 박지 말 것.** 폴백이 있으면 배포 설정값을 깜빡해도 조용히 약한 비밀로 떠서 세션/토큰 위조 위험. 필수값은 폴백 없이 부재 시 부팅 실패(fail-fast)로 처리한다. (엔진이 `Hardcoded Secret Fallback` 높음으로 잡는다 — 중복 finding 금지.)

### ② 사내 서버 배포 요건
- 실행 설정값: `NODE_ENV=production` 필수.
- Prisma `DATABASE_URL` 은 잠금(locked) 보관.
- AWS region(`BEDROCK_REGION`) 환경별 분리(jp/global).
- 포트: 앱 listen 포트(보통 3000)와 Dockerfile `EXPOSE` 일치.
- 시작 방법: 빌드(`nest build`) 후 `node dist/main.js` 형태 `CMD` 존재. Prisma 사용 시 `prisma generate` 가 빌드 단계에 포함됐는지.

---

## 4. React + Vite (`vite`)

### ① 보안 점검
- `VITE_*`(및 CRA 의 `REACT_APP_*`) 에 시크릿(`VITE_API_SECRET`·`VITE_*_API_KEY`·`VITE_*_TOKEN` 등) 들어가지 않았는지(클라이언트 번들 포함). **이건 엔진이 치명(`Secret in Build-time Variable`)으로 잡는다 — 중복 finding 금지, 엔진 결과를 그대로 쓴다.** 공개해도 되는 건 주소/공개 ID(`VITE_API_BASE_URL`·`VITE_*_APP_ID`)뿐.
- Sendbird AppId는 공개 가능하지만 API Token은 절대 클라이언트 노출 금지.
- `import.meta.env.MODE` 분기 처리 적절한지.
- postMessage 사용 시 `targetOrigin` 검증 누락 없는지.
- iframe 임베딩 시 X-Frame-Options 정책.

### ② 사내 서버 배포 요건
- 모든 `VITE_*` 는 **빌드 시 포함되는 값**(build) → 비밀 금지.
- 빌드 결과(`dist/`)는 정적 파일을 서빙하는 작은 웹서버(예: nginx, `serve`)로 컨테이너에서 띄운다. (외부 정적 호스팅 사용 금지 — 컨테이너 안에서 서빙.)
- 포트: 정적 서버 포트(nginx 80 등)와 Dockerfile `EXPOSE` 일치.
- 시작 방법: 멀티스테이지(빌드 → nginx/serve 로 복사) Dockerfile 권장. 운영 빌드에서 source map 비노출 권장.
- **Vite 인데 Express 등 앱 서버가 `dist/` 를 함께 서빙하는 하이브리드면 §11(Express/Node)도 함께 적용한다.** 엔진은 `framework:"vite"` 로 잡지만 이 섹션의 "nginx/serve 로 정적 서빙" 전제가 맞지 않는다. HEALTHCHECK 전용 경로도 `/`(정적)가 아니라 앱 프로세스 쪽 `/api/health` 여야 한다(§8 item67 ①). sidiz-sitting-lab 실사례 — `vite` 로 감지됐으나 실제로는 Express 가 `dist/` 서빙 + API 를 함께 담당해, 참고할 표준이 없는 상태에서 데이터 API 가 헬스체크 대상으로 선택됐다.

#### ②-1. `localhost` HEALTHCHECK = IPv6(`::1`) 불일치로 롤백 (item66 + R9-5 — nginx·정적, 그리고 모든 서버 앱 공통)
> Vite→nginx 뿐 아니라 **순수 정적 HTML 을 nginx:alpine 으로 서빙하는 모든 앱**, 그리고 **`0.0.0.0`(IPv4)로 바인딩하는 모든 서버 앱**(Node/Express·Python uvicorn·Go 등 — 그쪽은 §8 공통 규칙에서도 다룬다) 공통이다.

**증상:** 빌드·서빙은 정상인데 **HEALTHCHECK 자가진단만 실패** → Coolify 가 컨테이너를 unhealthy 로 보고 10회 재시도 후 **롤백**(신규 앱은 되돌릴 이전 컨테이너가 없어 결국 **404**). status.sh 가 잠깐 RUNNING 을 줬어도 실제로는 롤백된다.

**근본 원인(IPv6 불일치):**
- `nginx:alpine` 은 **기본 `default.conf` 에 `listen [::]:80;`(IPv6) 자동추가 스크립트(`10-listen-on-ipv6-by-default.sh`)** 를 넣는다 — 단, **custom conf 를 마운트/COPY 하면 그 스크립트가 스킵**된다. custom `.nginx.conf` 가 `listen 80;`(IPv4)만 가지면 nginx 는 IPv6 를 안 듣는다.
- Dockerfile `HEALTHCHECK` 이 `wget http://localhost/` 를 쓰면, alpine 의 `localhost` 는 보통 **`::1`(IPv6) 을 먼저** 시도 → nginx 가 IPv6 를 안 듣고 있어 **연결 거부** → healthcheck 실패 → 롤백.

**deploy-fix 가 nginx Dockerfile/conf 를 생성·수정할 때 지킬 규칙(둘 다 적용 권장):**
1. **HEALTHCHECK 는 `127.0.0.1`(IPv4 명시)로** — `localhost` 금지. custom conf 유무·IPv6 설정과 무관하게 안전:
   ```dockerfile
   HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
     CMD wget -q --spider http://127.0.0.1/ || exit 1
   ```
2. **custom nginx conf 를 둘 거면 `listen [::]:80;` 를 `listen 80;` 와 함께** 명시(IPv4/IPv6 둘 다 듣게 — 자동추가 스크립트 스킵 보완):
   ```nginx
   server {
     listen 80;
     listen [::]:80;
     ...
   }
   ```

**점검(deploy-readiness §5 연계):** nginx custom conf(`*.conf`/`nginx.conf`/`.nginx.conf`)가 있고 `listen [::]` 가 없는데 Dockerfile HEALTHCHECK 이 `localhost` 를 쓰면 → **높음**(배포 후 롤백→404 위험). 아래 grep 으로 확인:
```bash
CONF="$(ls nginx.conf .nginx.conf default.conf 2>/dev/null; find . -maxdepth 2 -name '*.conf' -path '*nginx*' 2>/dev/null | head)"
if [ -n "$CONF" ] && ! grep -rqE 'listen\s+\[::\]' $CONF 2>/dev/null; then
  grep -qiE 'HEALTHCHECK.*localhost' Dockerfile && echo "WARN: nginx custom conf 에 listen [::]:80 없음 + HEALTHCHECK localhost → IPv6 불일치로 롤백 위험(127.0.0.1 로 바꾸거나 listen [::]:80 추가)"
fi
```
→ 자동수정(`type:"healthcheck-ipv4"` — 구 `nginx-healthcheck` 포함): HEALTHCHECK 의 `localhost`→`127.0.0.1` **한 줄 치환**(가장 안전·최소·프레임워크 무관), 그리고 nginx custom conf 가 있으면 `listen [::]:80;` 동반 추가(Node/일반 서버 앱은 conf 가 없으니 한 줄 치환만으로 끝). 빌드·서빙 로직은 안 건드린다.

---

## 5. Streamlit (`streamlit`)

### ① 보안 점검
- `.streamlit/secrets.toml` 이 `.gitignore` 에 포함됐는지.
- `.streamlit/config.toml` 점검:
  - `enableCORS = false` → 중간 위험
  - `enableXsrfProtection = false` → 중간 위험
  - `gatherUsageStats = false` **필수(사내 정책 — 텔레메트리/데이터 외부 송신 방지).** **누락 시 엔진이 결정적으로 잡는다**(`Streamlit Telemetry Not Disabled`, medium — item14). `gatherUsageStats=false`(config.toml) 또는 `STREAMLIT_BROWSER_GATHER_USAGE_STATS=false`(env) 중 하나라도 있으면 면제. **엔진이 이미 finding 을 만드므로 같은 내용을 `deploy_fixes[]` 에 중복 기재하지 말 것**(엔진 finding 을 deploy-fix 가 처리). 단 어디에도 비활성 선언이 없으면 config.toml `[browser]` 섹션에 추가하도록 안내.
- `st.secrets["KEY"]` 로 접근하는 키들을 모두 추출해 배포 설정값으로 매핑. **`st.secrets["X"]` 직접 첨자 접근은 사내 서버에서 런타임 KeyError 로 깨진다** → 비침투 폴백(`st.secrets.get("X", os.environ.get("X"))` + `load_dotenv()`)으로 고친다(자동수정 `type:"secrets-to-env"` — deploy-fix SKILL ⑤-4, 항목25). 폴백의 두 번째 인자에 **실제 비밀값을 적지 말 것**(env 만, 폴백 리터럴 금지 — 엔진 `Hardcoded Secret Fallback`).
  - **(item48) 이미 안전한 폴백이 있으면 `secrets-to-env` 를 만들지 않는다(과수정 금지).** 앱이 이미 ① `st.secrets.get("X", os.environ.get("X"))`/`os.getenv("X")` 폴백, 또는 ② `try: st.secrets[...] except: os.environ[...]`(또는 `_get_secret()` 같은 헬퍼로 감싼) **try/except 폴백**을 갖고 있으면, 사내 서버 env 로 이미 동작하므로 **수정 대상이 아니다.** `st.secrets["X"]` **직접 첨자 접근이 폴백 없이 그대로** 남아 있는 경우만 `deploy_fixes[]` 에 `secrets-to-env` 를 넣는다. 각 키가 이미 폴백으로 감싸였는지 확인하고, 감싸인 키는 스킵한다(foam-nesting `_get_secret()` 처럼 헬퍼로 감싼 케이스는 자동수정 불필요).
- 파일 업로드 위젯 크기/형식 제한.
- 사용자 입력 → SQL/shell 실행 경로 없는지.
- **`st.image(...)` 등에 외부/사용자 제공 URL 을 그대로 넘기지 않는지(SSRF·외부 호출).** 외부 이미지 URL 은 사내망에서 막히거나 SSRF 통로가 될 수 있다 — 정적 자산은 리포지토리에 포함(`st.image("assets/logo.png")`)하거나 검증된 사내 경로만 사용. (`st.image`/`st.video`/`st.audio` 공통.)

### ② 사내 서버 배포 요건
- 사내 서버는 `secrets.toml` 을 직접 지원하지 않음 → `st.secrets["X"]` 가 런타임에 깨진다. **단, 코드를 통째로 `os.environ` 으로 바꾸면 로컬 `secrets.toml` 실행이 파괴되므로 소스 최소 변경(비침투적)이 원칙이다(항목25):** 진입부에 `load_dotenv()` 한 줄 + `st.secrets.get("X", os.environ.get("X"))` 폴백만 추가하면 로컬(secrets.toml)·사내 서버(설정값) 둘 다 동작한다. `.env.example`(빈 키)과 로컬 실행 안내를 함께 둔다. 이 자동수정은 deploy-fix `type:"secrets-to-env"` 가 처리한다(deploy-fix SKILL ⑤-4). (시작 스크립트에서 env→`secrets.toml` 변환 방식도 가능하나 더 무겁다.)
- 텔레메트리 비활성: `gatherUsageStats=false`(또는 `STREAMLIT_BROWSER_GATHER_USAGE_STATS=false`) 필수.
- 포트: 보통 `8501`. Dockerfile `EXPOSE 8501` + 실행 시 `--server.port=8501` 일치.
- 시작 방법: `CMD` 가 `streamlit run app.py --server.port=8501 --server.address=0.0.0.0` 형태인지(`0.0.0.0` 바인딩 필수 — 안 하면 컨테이너 밖에서 접속 불가).

---

## 6. FastAPI (`fastapi`)

### ① 보안 점검
- `DEBUG`/`RELOAD` 운영 비활성.
- CORS Middleware origin 화이트리스트(`*` 금지). **`allow_origins=["*"]` + `allow_credentials=True` 조합은 특히 위험(자격증명 포함 교차출처 허용) — 둘 다 보이면 높음.** **단, 백엔드가 프론트를 같은 컨테이너에서 same-origin 으로 서빙하면(`app.mount("/", StaticFiles(...))` 등) `CORSMiddleware` 자체가 불필요** → 제거 권고(경고)·자동제거(deploy-fix `type:"cors-remove-same-origin"`). 확신 판정·오탐 가드는 `../deploy-check/references/deploy-readiness.md` §11 / `multiservice-detect.md` §6.
- OAuth2/JWT 미들웨어가 모든 보호 라우트에 적용됐는지.
- Pydantic Settings로 환경변수 검증(필수 변수 누락 감지). 시크릿 `Field(default=...)` 에 실제 비밀값을 박지 말 것(폴백 하드코딩 — 엔진 점검과 동일).
- `/docs`·`/redoc` 운영 노출 시 보호 여부.
- **정적 서빙 루트가 서버 폴더 전체가 아닌지: `StaticFiles(directory=".")` 처럼 루트(`.`) 를 통째로 마운트하면 소스·`.env`·설정이 URL 로 노출된다.** 전용 폴더(`directory="static"`)로 좁힌다(자동수정 `type:"static-folder"` — 항목35). 어떤 파일이 공개여도 되는지는 사람 판단(파일 이동은 안내만).

### ② 사내 서버 배포 요건
- 포트: uvicorn/gunicorn listen 포트(보통 8000)와 Dockerfile `EXPOSE` 일치.
- 시작 방법: `CMD` 가 `uvicorn main:app --host 0.0.0.0 --port 8000`(또는 gunicorn+uvicorn worker) 형태. `--host 0.0.0.0` 필수.
- **(item47) `CMD` 의 `uvicorn <모듈>:<앱>` 이 실제 파일·변수와 맞는지 검증한다.** FastAPI 앱은 `if __name__ == "__main__"` 없이 ASGI 서버가 `모듈:앱` 문자열로 임포트하는 구조가 흔해, `모듈:앱` 이 틀리면(파일명·변수명 불일치) 컨테이너가 `ModuleNotFoundError`/`AttributeError` 로 **기동 즉시 죽는다.** LLM 판단에만 맡기지 말고 결정적으로 대조:
  ```bash
  # CMD 의 uvicorn/gunicorn 대상(module:var) 추출
  grep -oiE '(uvicorn|gunicorn)[^\n]*\b([a-zA-Z0-9_.]+):([a-zA-Z0-9_]+)' Dockerfile 2>/dev/null
  # 예 'main:app' → main.py 안에 app = FastAPI(...) 가 있나 (모듈은 . 를 / 로, 파일 존재 + 변수 정의 확인)
  #  MODULE=main VAR=app 이면:  test -f main.py && grep -qE "^\s*app\s*=\s*FastAPI" main.py
  ```
  - `모듈`(`.` → 디렉터리 구분)에 해당하는 `.py` 파일이 없거나, 그 파일에 `<앱> = FastAPI(...)`(또는 `= APIRouter`/할당) 정의가 없으면 → **높음**(기동 실패). 화면 문구: "앱을 켜는 명령이 가리키는 위치(파일·이름)를 찾지 못해요 — 시작 명령의 `모듈:앱` 이름을 실제 파일과 맞춰야 켜집니다."
  - `--factory` 옵션이면 `<앱>` 이 함수(호출 시 앱 반환)일 수 있으니 변수/함수 둘 다 허용.
- 의존성: `requirements.txt`/`pyproject.toml` 이 이미지 빌드에 설치되는지.

---

## 7. Django (`django`)

### ① 보안 점검
- `DEBUG=False` 운영 환경.
- `ALLOWED_HOSTS` 명시(`*` 금지).
- `SECRET_KEY` 환경변수 분리(코드에 박지 않음).
- `SECURE_SSL_REDIRECT=True`, `SESSION_COOKIE_SECURE=True`, `CSRF_COOKIE_SECURE=True`.
- `django.contrib.admin` 운영 노출 시 IP 화이트리스트.
- `manage.py` 명령에 평문 비밀번호 인자 미사용.

### ② 사내 서버 배포 요건
- 정적 파일: `collectstatic` 이 빌드/시작 단계에 포함됐는지(whitenoise 등).
- DB 마이그레이션: 시작 스크립트에서 `migrate` 실행 여부(또는 별도 단계).
- 포트: gunicorn listen 포트(보통 8000)와 Dockerfile `EXPOSE` 일치.
- 시작 방법: `CMD` 가 `gunicorn <proj>.wsgi:application --bind 0.0.0.0:8000` 형태. `0.0.0.0` 바인딩 필수.

---

## 8. 공통 — Dockerfile 점검 (모든 프레임워크 공통)

배포가능성 점검은 `deploy-readiness.md` 가 본진이지만, Dockerfile 내용의 보안·품질 점검은 여기서도 본다:
- `FROM` 이 공식/검증 이미지인지(Alpine, Debian slim 등).
- 멀티스테이지로 빌드 산출물만 최종 이미지에 포함하는지.
- `USER` 지시자로 non-root 실행하는지(root 실행 지양).
- `COPY .` 시 `.dockerignore` 에 `.env`, `.git`, `node_modules` 가 포함됐는지(시크릿/불필요 파일 유입 방지). **(item54) `node_modules/` 가 `.dockerignore` 에 없으면 특히 위험:** `RUN npm install`(또는 `npm ci`)로 컨테이너 안(linux)에 맞는 의존성을 설치한 뒤 `COPY . .` 가 **로컬(예: Windows/mac) node_modules 를 덮어써** 네이티브 바이너리 불일치·플랫폼 오류로 런타임 크래시가 난다. Node 앱은 `.dockerignore` 에 `node_modules` 가 **반드시** 있어야 한다 — 없으면 **높음**. 없으면 자동수정으로 `.dockerignore` 에 `node_modules`(+`.env`·`.git`) 한 줄씩 추가.
- `ENV` 로 시크릿을 직접 박지 않았는지(반드시 런타임 주입).
- `EXPOSE` 포트가 앱 실제 포트·사내 서버 설정과 일치하는지.
- `HEALTHCHECK` 정의 권장. **(item R9-5 — 모든 서버 프레임워크 공통) HEALTHCHECK 는 `localhost` 대신 `127.0.0.1`(IPv4 명시)로 쓴다.** 앱이 `0.0.0.0`(IPv4 전용)으로 바인딩하는데(Node `app.listen(PORT,'0.0.0.0')`·Python uvicorn/gunicorn `--host 0.0.0.0`·Go 등) HEALTHCHECK 가 `wget/curl http://localhost/` 면, alpine 의 `localhost` 가 `::1`(IPv6) 을 먼저 시도해 **연결 거부 → unhealthy → Coolify 롤백 → 신규 앱 404**(빌드·서빙은 정상, 자가진단만 실패 — fursys-import 실사례). **`0.0.0.0` 바인딩 + HEALTHCHECK `localhost` 조합이면 높음** → `127.0.0.1` 로 한 줄 교정(자동수정 `type:"healthcheck-ipv4"`). 앱이 이미 IPv6 도 듣거나 HEALTHCHECK 가 이미 `127.0.0.1`/`[::1]` 이면 정상(오탐 가드). nginx 정적 케이스는 §4 ②-1(custom conf `listen [::]:80` 동반)로, 그 외 서버 앱은 여기 공통 규칙으로 본다. 탐지 grep 은 `../deploy-check/references/deploy-readiness.md` §5-1(B).
- **(item67 — 모든 프레임워크 공통) HEALTHCHECK 은 두 가지를 본다: ① 전용 경로가 있는가 ② 그 경로가 헬스체크로서 동작하는가.**

  **증상:** 빌드·서빙·화면이 전부 정상이라 검토로는 보이지 않는데, 점검 주기마다 테이블 전량이 DB→서버로 전송돼 egress 만 쌓인다(sidiz-sitting-lab 실사례 — `/api/reports` 를 30초마다 호출 → 112행 × 7.3KB × 2,880회 = **일 2.35GB**, 조직 내 최다 egress 유발 쿼리로 지목).

  **① 전용 경로가 있는가.** 헬스체크는 **이 용도로만 존재하는 경로**를 찔러야 한다. 화면·업무용 엔드포인트를 빌려 쓰면 그 엔드포인트의 성격(비용·조건부 노출)이 그대로 헬스체크에 옮겨온다.

  | 앱 유형 | 전용 경로 | 앱 코드 |
  |---|---|---|
  | nginx 정적(앱 프로세스 없음) | `/` | 추가 없음 — 증명할 앱 프로세스가 없다 |
  | Express / NestJS / 일반 Node | `/api/health` | 라우트 한 줄 |
  | FastAPI / Flask | `/health` | 라우트 한 줄 |
  | Django | `/health/`(끝 슬래시 — `APPEND_SLASH` 관례) | `urls.py` 한 줄 + 뷰 한 줄 |
  | Next.js | `/api/health`(route handler) | 파일 1개 |
  | Streamlit | `/_stcore/health` | 내장 |
  | Spring Boot | `/actuator/health` | Actuator 의존성 |
  | 하이브리드(정적+API 한 컨테이너) | 앱 프로세스 쪽 `/api/health` | 라우트 한 줄 |

  **앱 프로세스가 있으면 그 프로세스가 처리하는 경로를 쓴다** — nginx 가 정적 파일만 돌려주는 경로를 쓰면 뒤의 앱이 죽어도 200 이 나와 놓친다. 반대로 **정적 사이트에 `/api/health` 를 강제하지 말 것** — nginx conf 에 `location /api/health { return 200; }` 를 넣으면 custom conf 가 생겨 `nginx:alpine` 의 `10-listen-on-ipv6-by-default.sh` 가 스킵되고 §4 ②-1 의 IPv6 롤백 함정에 새로 걸린다.

  **Dockerfile 부재로 생성 지침(`aiPrompt`)을 쓸 때:** 위 표에서 대상을 **명시**하고, 앱에 그 경로가 없으면 **"Dockerfile 만 만들지 말고 그 엔드포인트를 앱 코드에 함께 추가"** 를 지침에 넣는다. 범위를 Dockerfile 로만 한정하면 기존 API 중에서 고르게 되어 위 실사례가 재발한다(sidiz 는 정확히 이 경로로 발생).

  **② 그 경로가 동작하는가 — 네 조건**
  - **(a) 항상 200 인가.** 환경변수·빌드 조건에 따라 사라지는 경로면 설정 한 줄에 배포가 깨진다. 프레임워크 내장 문서(FastAPI `/docs`·`/redoc`, Swagger UI)가 대표적 — 운영에서 끄는 게 정석이라 `ENV=production` 순간 404 → unhealthy → 롤백(fursys-sales-dashboard/backend: `docs_url="/docs" if ENV != "production" else None`). **중간**
  - **(b) 싸게 반환하는가.** 응답 크기가 **데이터 양에 비례하면 안 된다.** DB 접근은 `SELECT 1`·`count(*)`·`LIMIT 1` 수준까지만. **`wget --spider`(본문 미수신)로 바꿔도 해결되지 않는다** — DB→서버 전송은 서버가 쿼리를 실행하는 순간 이미 발생하므로 **경로 자체를 바꿔야** 한다. **중간**
  - **(c) 연결이 되는가.** 기존 **item R9-5**(바로 위 불릿)를 그대로 적용(`localhost`→`127.0.0.1`). 상세는 §4 ②-1, 탐지는 `../deploy-check/references/deploy-readiness.md` §5-1. **높음** · 자동수정 `type:"healthcheck-ipv4"`
  - **(d) 점검 명령이 이미지에 있는가. 기준은 `HEALTHCHECK` 이 도는 스테이지 — 멀티스테이지면 마지막 `FROM`** 이다(빌더 alpine + 런타임 nginx/Debian 이 이 룰셋의 정준 골격이라 첫 `FROM` 을 보면 틀린다). alpine(busybox)엔 `wget` 이 있고 `curl` 은 없다 → `wget -q --spider`. **`nginx:*`(alpine 제외)·`*-slim`·`debian:*`·`ubuntu:*` 엔 둘 다 없다** → 설치 줄을 함께 넣거나, Python 이미지면 `python -c "urllib.request.urlopen(...)"` 로 외부 명령 없이 푼다. 반대로 **`node:20`·`python:3.12` 처럼 변종 접미사가 없는 full 이미지는 buildpack-deps 기반이라 둘 다 있다** — 설치 줄을 넣을 필요가 없다. 없는 명령을 쓰면 기동은 정상인데 헬스체크만 ExitCode 1 로 실패해 자동 롤백(iloom-channel-sales-dashboard 실사례 2026-08-24, 해당 Dockerfile 주석에 기록됨). **높음** · 이미지별 판정표는 `../deploy-check/references/deploy-readiness.md` §5-2 (d).

  > **DB 를 볼지 말지:** 컨테이너 헬스체크의 유일한 대응은 **재시작**이다. 재시작으로 고쳐지는 문제(프로세스 행·이벤트 루프 블로킹·메모리 누수)만 감지하는 게 맞고, DB·외부 API 장애는 재시작으로 고쳐지지 않으므로 **기본은 보지 않는다**(k8s liveness 성격). 특히 **프론트를 같은 컨테이너에서 서빙하는 구조**면 DB 장애 시 프론트까지 함께 죽어 폴백 설계가 무력화되므로 넣지 말 것.

  **자동수정:** (c) 는 `type:"healthcheck-ipv4"`(한 줄 치환), (d) 는 `type:"healthcheck-cmd-missing"`(설치 한 줄 — **마지막 `FROM` 스테이지에** 넣어야 한다). **(a)(b) 는 자동수정 대상이 아니다** — 앱 코드에 새 엔드포인트를 추가해야 하므로 `deploy_fixes` 에 담지 말고 경고 + 복붙 프롬프트로만 안내한다.
  탐지·판정은 `../deploy-check/references/deploy-readiness.md` §5-2.
- **(Node/npm 계열 공통 — Next.js·NestJS 등) 빌드 단계에서 `NODE_ENV=production` 으로 의존성을 설치하지 않았는지.** 빌드 도구가 `devDependencies` 에 있으면 스킵되어 빌드가 실패한다. `ENV NODE_ENV=production` 은 실행(runner) 스테이지에서만 두고, 설치/빌드 스테이지에는 두지 않는다. (상세·탐지 grep·정준 Dockerfile 골격은 Next.js ②-1/②-2 참조.)
- **(Node/npm 계열 공통) `RUN npm ci` 를 쓰는데 `package-lock.json` 이 없으면 첫 빌드가 반드시 실패한다.** `npm ci` 는 락파일 필수(없으면 즉시 에러 종료) → **높음(확정 실패, letus-edu 실사례)**. 자동수정 `type:"npm-ci-no-lock"` = `npm ci`→`npm install` **한 줄 치환**(락파일을 새로 만드는 게 아님 — §1 ②-2 정준 골격이 `npm install` 을 쓰는 이유와 동일: Windows 개발 PC 락은 linux-musl 네이티브 의존을 누락해 alpine `npm ci` 가 깨진다). **오탐 가드:** 이미 `npm install` 이거나 `package-lock.json` 이 존재하면 그대로 둔다(락파일이 있으면 `npm ci` 가 재현성에 유리). 탐지 grep 은 `../deploy-check/references/deploy-readiness.md` §1(Dockerfile 내용 함정 점검).

---

## 11. Express / 일반 Node 백엔드 (`express` / `node`) — (item53)

> 엔진이 `package.json` 의존성으로 감지한다: `express` → `express`, `fastify`/`koa`/`hapi`/`restify` → `node`, 서버 프레임워크 의존성은 없지만 소스에 `http.createServer(...).listen()` / `app.listen()` 같은 서버 기동이 보이면 `node`. (이전엔 이 앱들이 `unknown` 으로 잡혀 프레임워크별 안내가 비었다 — 배포는 됐으나 점검이 얕았다.) **next/nest/vite 가 우선**하므로(Nest·Next 는 내부적으로 express 를 쓰지만 각자 값으로 잡힘) 이 섹션은 순수 Express/Node 서버에만 적용된다.

### ① 보안 점검
- **정적 서빙 루트: `express.static(".")`/`express.static(__dirname)` 금지 — 서버 루트 전체(소스·`.env`·설정)가 URL 로 노출된다.** 전용 폴더(`express.static("public")`)로 좁힌다. (Flask `static_folder="."`·FastAPI `StaticFiles(directory=".")` 와 같은 함정.)
- **시크릿 폴백 하드코딩 금지:** `process.env.SESSION_SECRET || "dev-secret"` 같은 폴백 리터럴 금지(세션·JWT 서명 위조 위험). 부재 시 부팅 실패(fail-fast). (엔진이 `Hardcoded Secret Fallback` 으로 잡으니 중복 finding 만들지 말 것.)
- **CORS:** `cors()` 를 옵션 없이 전역 적용하면 `Access-Control-Allow-Origin: *` — origin 화이트리스트로 좁힌다. 자격증명(`credentials:true`) + `*` 조합은 특히 위험. **단, 백엔드가 프론트를 같은 컨테이너에서 same-origin 으로 서빙하면(`express.static(...)` + API 라우트 동거) `app.use(cors(...))` 자체가 불필요** → 제거 권고(경고)·자동제거(deploy-fix `type:"cors-remove-same-origin"`). 확신 판정·오탐 가드는 `../deploy-check/references/deploy-readiness.md` §11 / `multiservice-detect.md` §6.
- **`helmet` 등 기본 보안 헤더**, body-parser 크기 제한, 사용자 입력 → SQL(파라미터 바인딩)·`child_process`(쉘 주입)·경로조작 점검.
- `app.listen(PORT, "0.0.0.0")` 자체는 컨테이너 배포에 필요(아래 ②) — 보안 문제 아님.

### ② 사내 서버 배포 요건
- 포트: `app.listen(<포트>)` 값과 Dockerfile `EXPOSE`·사내 서버 설정 일치. 포트는 `process.env.PORT` 로 받는 게 안전.
- 바인딩: `app.listen(PORT, "0.0.0.0")` 로 컨테이너 외부 접속 허용(`localhost`/`127.0.0.1` 바인딩이면 컨테이너 밖에서 못 붙는다).
- **HEALTHCHECK 는 `127.0.0.1`(IPv4) 로 — §8 공통 규칙(item R9-5) 적용.** `0.0.0.0` 바인딩 + `HEALTHCHECK localhost` 조합은 alpine 에서 `::1`(IPv6) 우선 시도로 롤백을 부른다(자동수정 `type:"healthcheck-ipv4"`).
- **HEALTHCHECK 전용 경로는 `/api/health`(§8 item67 ①).** 앱에 없으면 라우트 한 줄을 함께 추가한다 — 데이터 목록 API 를 대상으로 쓰지 않는다.
  ```dockerfile
  HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD wget -q --spider http://127.0.0.1:3001/api/health || exit 1
  ```
  ```js
  app.get('/api/health', (_req, res) => res.json({ ok: true }));
  ```
  DB 연결까지 보려면 `SELECT 1` 까지만. **단 프론트를 같은 컨테이너에서 서빙하는 구조면 넣지 말 것**(§8 item67 ② 박스).
- `.dockerignore` 에 `node_modules` 필수(§8 item54) — `RUN npm install` 후 `COPY . .` 가 로컬 node_modules 를 덮어 네이티브 바이너리 불일치 크래시.
- 시작 방법: `CMD ["node","server.js"]`(또는 `npm start`). ts-node 같은 개발 실행기 대신 빌드 산출물(`node dist/…`) 권장.
- 의존성: `package.json`/lock 이 이미지 빌드에 설치되는지(§1 Next.js ②-1 의 `npm install` vs `npm ci` 주의 동일 적용).

---

## 9. Flask (엔진은 `unknown`/Python 으로 감지 — Python 앱이면 함께 본다)

> 엔진 `target.framework` 에 Flask 전용 값은 없다(보통 `unknown`). **코드에 `from flask import` / `Flask(__name__)` 가 보이면** 이 섹션을 함께 본다.

### ① 보안 점검
- **`static_folder="."`(또는 `static_folder=os.getcwd()`) 금지 — 서버 루트 전체(소스·`.env`·설정)가 URL 로 노출된다.** 전용 폴더(`static_folder="static"`)로 좁힌다. 자동수정 `type:"static-folder"`(항목35) — 폴더 인자 한 줄만 좁히고, 공개 자산 이동은 사람 판단(안내만). (FastAPI `StaticFiles(directory=".")`·Express `express.static(".")` 도 같은 함정.)
- **`app.run(debug=True)` / `FLASK_DEBUG=1` 운영 금지.** 디버거(Werkzeug)가 켜지면 예외 페이지에서 **임의 코드 실행(PIN 우회 시)** + 소스 노출. 운영은 `debug=False`(기본), WSGI 서버(gunicorn)로 띄운다.
- **`app.secret_key` / `SECRET_KEY` 폴백 하드코딩 금지: `app.secret_key = os.environ.get("SECRET_KEY", "dev")` 같은 폴백 리터럴 금지** — 세션 쿠키 위조 위험. 부재 시 부팅 실패(fail-fast). (엔진이 `Hardcoded Secret Fallback` 으로 잡는다.)
- `app.run(host="0.0.0.0")` 자체는 컨테이너 배포에 필요(아래 ②) — 보안 문제 아님. 문제는 `debug=True` 와의 조합.
- 사용자 입력 → SQL(파라미터 바인딩 여부)·`render_template_string`(SSTI)·`subprocess`(쉘 주입) 경로 점검.

### ② 사내 서버 배포 요건
- 운영은 `flask run`(개발 서버) 대신 **gunicorn**: `CMD ["gunicorn","-b","0.0.0.0:8000","app:app"]`. `0.0.0.0` 바인딩 필수.
- 포트: gunicorn `-b` 포트와 Dockerfile `EXPOSE` 일치(보통 8000).
- 의존성: `requirements.txt` 가 이미지 빌드에 설치되는지. `gunicorn` 이 deps 에 포함됐는지.
- 정적 파일: 전용 `static/` 폴더만 서빙(위 ① 참조).

---

## 10. Firebase / 외부 PaaS 의존 (사내 부적합 — 차단)

> 사내 보안 정책상 **외부 호스팅·외부 백엔드 PaaS 의존은 차단 대상**이다. 코드/설정에 아래 신호가 보이면 **높음**으로 올리고, 사내 대체안을 안내한다(외부 호스팅 가이드는 만들지 않는다 — 사내 Coolify·fgdw 전제).

### 점검 신호
- **외부 호스팅 배포 설정 파일 존재**: `vercel.json`·`netlify.toml`·`render.yaml`(Render)·`firebase.json`(hosting)·`.firebaserc`·`app.yaml`(GAE)·`Procfile`(Heroku)·`fly.toml`(Fly.io)·`railway.json`(Railway) 등 → 사내 Coolify 단일 컨테이너 + Dockerfile 로 전환 필요(높음).
- **GitHub Actions 등 외부 CI/CD 워크플로우**(item33): `.github/workflows/*.yml` 에 **외부 호스팅 배포 단계**가 있으면(예: `amondnet/vercel-action`·`nwtgck/actions-netlify`·`FirebaseExtended/action-hosting-deploy`·`render deploy`·`flyctl deploy`·`aws s3 sync`·외부 PaaS 토큰 사용) 사내 정책 위반(높음) → 배포는 사내 Coolify(git push 자동) 전제, 사내 CI 는 GitLab(`git.fursys.com`) 을 쓴다. **단순 테스트/린트만 도는 `.github/workflows` 는 위반 아님** — 배포·릴리스 스텝이 외부 호스팅을 가리키는 경우만 경고(과탐 주의).
- **Firebase 클라이언트 SDK 로 백엔드 대체**: `firebase/firestore`·`firebase/auth`·`firebase/storage` 직접 호출로 DB/인증/스토리지를 외부 Firebase 에 의존 → **회사 데이터가 사외에 저장된다** → **치명 → 배포 차단**(§10-2 의 "사외 저장" 판정과 동일 기준 — 저장소가 Firebase 냐 사외 Supabase 냐만 다르다). 사내 DB/스토리지 발급받아 이전해야 풀린다(**신청·문의는 AI추진팀** · 안내 문서 https://ai-library.hub.fursys.com/guides/data-db/supabase). **배포될수록 사외에 데이터가 더 쌓이므로 옮기기 전에는 막는 것이 맞다.**
  - 단 **Firebase 를 데이터 저장이 아닌 용도로만** 쓰는 경우(예: 알림용 FCM 토큰만)는 사외 저장이 아니므로 치명이 아니다 — 높음으로 안내한다. 판단 기준은 **"회사 자료가 저기 쌓이는가"** 다.
- **Firebase Admin SDK 서비스계정 키**: `firebase-adminsdk-*.json`·`serviceAccountKey.json` 이 repo 에 있으면 **치명**(개인키 git 노출 — 엔진 `Service Account Key in Git` 으로 잡힌다). 즉시 폐기·재발급.
- **외부 서버리스/Edge 함수**: `functions/`(Firebase Functions)·`api/`(Vercel Functions)·Cloudflare Workers(`wrangler.toml`) → 사내 컨테이너 단일 앱으로 합치기 안내(높음).
- **Supabase 는 §10-2 로 간다** — Supabase 는 사내가 **실제로 제공하는** 저장소이므로 Firebase 처럼 일괄 차단하면 안 된다. DB 냐 Storage 냐로 갈리고, 사내 프로젝트냐 개인 프로젝트냐로 또 갈린다. 아래 §10-2 를 반드시 읽고 판정할 것.

### 대체 안내(쉬운 우리말)
- "이 앱은 외부 호스팅/외부 데이터베이스(Firebase 등)에 기대고 있어요. 사내 보안 정책상 외부 호스팅은 쓸 수 없어, 사내 서버(컨테이너)와 사내 데이터 저장소로 옮겨야 해요." 라고 알리고, 외부 의존을 어디서 쓰는지(파일·기능) 짚어 준다. **외부 호스팅으로 배포하는 방법은 안내하지 않는다.**

### 전환 과도기 앱 — "보안증상 제거 ≠ 구조 정상화" (item50·51·61·65 통합)
외부 SaaS(Supabase 등)→사내로 **옮기다 만** 앱은, deploy-fix 가 노출 키를 빈 값(`''`)/env 로 만들어 **치명을 없애고 verdict 를 ok** 로 만들 수 있다. 하지만 그건 **보안 증상만 없앤 것**이고 구조는 그대로다 — ① 구 클라이언트(Supabase) 코드와 신 백엔드 코드가 **동시 존재(이중 백엔드)**, ② `IS_FURSYS = location.hostname.includes('fursys.com')` 같은 **호스트명 기반 분기**로 배포 후에도 브라우저에 외부 SaaS 코드/키 잔존(item51), ③ Google Sheets `gviz/tq`·Apps Script 직접 호출 등 **브라우저의 외부 서비스 직접 의존**(item65) 이 남아 인트라넷에서 동작 불가할 수 있다.

**검토 신호(하나라도 → "구조 미완" 별도 경고, verdict 와 무관):**
```bash
# 이중 백엔드: 외부 SaaS 클라이언트가 아직 남아 있나
grep -rniE '@supabase/supabase-js|createClient\(|firebase/(firestore|auth)|gviz/tq|script\.google\.com/macros' . \
  --include='*.js' --include='*.jsx' --include='*.ts' --include='*.tsx' --include='*.html' --include='*.vue' \
  2>/dev/null | grep -viE '/(node_modules|\.venv|dist|build)/' | head
# 호스트명 기반 환경분기(item51)
grep -rnoE 'location\.hostname[^\n]{0,40}(includes|indexOf|===|==)' . \
  --include='*.js' --include='*.jsx' --include='*.ts' --include='*.tsx' --include='*.html' --include='*.vue' \
  2>/dev/null | grep -viE '/(node_modules|\.venv|dist|build)/' | head
```
- **판정:** 위 신호가 있고 **동시에 사내 경로(`/api/...`)로도 접근**하면 = 전환 과도기(이중 백엔드). → **"구조 미완" 경고(중간)를 리포트에 별도 표시**한다. **verdict 는 막지 않는다**(치명이 이미 해소됐으면 ok 유지 — deploy-readiness §7 불변). 화면 문구: "보안상 급한 문제(노출된 키)는 막았어요. **다만 이 앱은 예전(외부 서비스) 방식과 새(사내) 방식이 섞여 있어**, 일부 화면은 사내에서 데이터가 안 나올 수 있어요. 구조를 사내 방식 하나로 정리하는 건 앱을 만든 분이 결정해 주셔야 해요(어디를 정리할지 짚어 드릴게요)." + 구 클라이언트/분기 위치를 짚어 준다.
- **key→`''` 의 한계 명시(item61):** deploy-fix 가 외부 SaaS 키를 빈 값/env 로 만들어 "치명 해소"가 됐어도, **그 키를 쓰던 기능은 여전히 외부 서비스를 호출**하려 한다(값만 비었을 뿐 코드 경로는 살아 있음) → 인트라넷에서 실패. "키를 뺐다=해결"이 아니라 **"그 기능을 사내 방식으로 바꿔야 완성"** 임을 위 경고로 알린다. (이건 §9-2 정적/내부 API 판정과 짝 — §9 는 내부/localhost, §10 은 외부 SaaS 직접의존.)
- **(item52) 외부 CDN 이미지 대량 직접참조 → 낮음(방화벽서 깨질 수 있음).** `<img src="https://<외부CDN>/...">` 를 대량 인라인(예 sidiz 342개)하면 사내 방화벽에서 외부 CDN 이 막힐 때 이미지가 안 뜬다. 배포는 되고 기능은 살아있으니 **낮음(경고만)** — "이미지를 외부 주소에서 불러와요. 사내망에서 외부가 막히면 이미지가 안 보일 수 있어요(기능엔 지장 없음). 자주 쓰는 이미지는 앱에 포함하는 게 안전해요." 소수(로고 1~2개 등)면 노이즈이니 **다수(수십 개↑)일 때만** 언급.

---

## 10-2. Supabase — DB 는 Postgres 접속만(키 방식은 차단) · Storage 는 키 방식이 정상 (supapolicy)

> Supabase 는 **사내가 실제로 제공하는** 저장소다(Firebase 처럼 일괄 차단 대상이 아니다). 그래서 "Supabase 를 쓴다"가 아니라 **"어떻게 쓰나"** 로 판정한다.
>
> **사내가 허용하는 DB 접근 방식은 Postgres 접속(서버사이드) 하나뿐이다.** 그러므로:
> 1. **DB 를 `URL + 키` 로 접근하면 → 치명 → 배포 차단.** 프로젝트가 사내든 개인이든 상관없다(방식 자체가 위반). **개인 Supabase 는 대개 이 형태라 여기서 걸린다 — 프로젝트 목록 없이도 잡힌다.**
> 2. **Storage 는 `URL + publishable/anon key` 가 사내 운영 방식이라 정상**이다. 절대 같이 묶어 잡지 말 것.
>
> 그래서 이 절의 실무는 **"DB 호출인가 Storage 호출인가"를 가르는 것**이다 — 그게 전부다. 근거·불변식은 `docs/CONTRACTS.md §13`.

### ⚠️ 먼저 알아야 할 것 — **방식은 검토가 판정하고, 사내/사외(ref)는 서버가 판정한다**
사내 Supabase **도 Supabase 클라우드**다. 사내 프로젝트도 `*.supabase.co` / `aws-*.pooler.supabase.com` 을 쓴다. 그래서 **`*.supabase.co` 가 보이면 외부 → 차단, 이라고 판정하면 사내 앱을 오탐한다.**

사내/개인을 가르는 유일한 값은 **project ref**(주소·접속문자열의 20자 식별자)인데, **그 목록을 이 문서에 적지 않는다.**
- 적어 두면 사내 Supabase 프로젝트가 늘 때마다 이 파일을 고쳐야 하고, **플러그인이 갱신되기 전까지 정상 사내 앱한테 "사외라 차단"이라고 말하게 된다.** 목록이 여러 곳에 복사되는 순간 갱신이 어긋난다.
- **그래서 ref 로 사내/사외를 판정하지 않는다.** 대신 **방식으로 판정한다** — 사내가 허용하는 DB 접근은 Postgres 접속 하나뿐이므로, `URL + 키` 로 테이블을 읽고 쓰면 **어느 프로젝트든 위반**이다(아래 판정 절). **목록이 필요 없으니 프로젝트가 늘어도 이 문서를 고칠 일이 없다.**
- **검토(여기)의 역할:** ① **DB 접근인지 Storage 접근인지 가르고**(코드를 읽어야만 알 수 있는 일이라 이게 검토의 몫이다), ② `URL + 키` 로 DB 를 쓰면 **치명으로 올려 배포를 막는다**, ③ 발견한 project ref 는 **리포트에 적어 사용자가 확인하게** 한다(단정하지 않는다).
- 사내 DB(schema)·Storage(bucket) 는 신청해서 **발급**받는다. 코드에 있는 schema/bucket 이름이 발급분인지는 **검토자가 알 수 없다**(발급 대장은 사내 Supabase 의 `bot_admin` 에 있고 서버만 읽는다) — 안내에서 "발급받은" 이라고만 쓰고 대조는 서버·관리자에게 맡긴다.

#### 사내 발급분 지문 — 이름 형태로 알아본다 (값이 아니라 형태만 본다)
| 용도 | 형태 | 핵심 지문 |
|---|---|---|
| **DB(허용된 유일한 DB 방식)** | `postgresql://app_<YYMMDD>_<코드>_user.<사내ref>:<비밀번호>@aws-<n>-ap-northeast-2.pooler.supabase.com:5432/postgres` | **username 이 `<발급유저>.<ref>` 형태**(Supabase pooler 규약) — `.` 뒤 ref 로 사내/개인을 가른다 |
| **Storage(허용)** | `https://<사내ref>.supabase.co` + **publishable key** `sb_publishable_…` + 버킷 `bkt_<YYMMDD>_<코드>` | `sb_publishable_` 은 Supabase **신규 키 형식**(구 `anon` 키의 후신)이며 **공개 전제 값** — 소스에 있든 env 에 있든 보안 문제가 아니다. JWT 가 아니라 엔진에도 안 걸린다 |
- ⚠️ **`anon`/`sb_publishable_` 키는 소스에 있어도 보안 문제가 아니다.** Supabase 가 **공개하라고 만든 값**이고, 프론트엔드 앱이면 env(`VITE_*`/`NEXT_PUBLIC_*`)로 빼도 **번들에 인라인돼 어차피 브라우저에 간다** — 보안상 얻는 게 없다. **"키가 노출됐다"로 finding 을 만들지 말 것.** 보안은 그 키가 아니라 프로젝트 쪽 정책이 지킨다.
  - 다만 **구형 anon 키는 JWT 형태라 엔진에 걸려 배포가 막힌다** — 그건 값의 위험이 아니라 모양 때문이며, 처리는 아래 절을 따른다.
  - **`service_role` 키는 정반대다.** 브라우저에 **가면 안 되는** 값이라 `VITE_*`/`NEXT_PUBLIC_*` 에 들어가면 엔진이 `Secret in Build-time Variable`(**치명**)로 잡고, 그게 맞다. `sb_secret_…`·`SUPABASE_SERVICE_ROLE_KEY` 도 같다.

#### 구형 JWT anon 키가 엔진 `SEC-07`(치명)에 걸릴 때 — **신형 키로 교체가 정답**
Supabase 는 키 체계를 바꿨다. 판정 전에 **어느 세대의 키인지** 먼저 본다:

| 세대 | 형태 | 엔진 SEC-07 | 상태 |
|---|---|---|---|
| **신형** | `sb_publishable_…` / `sb_secret_…` | JWT 가 아니라 **안 걸림** | 현행. 사내 발급도 이것 |
| **구형(legacy)** | `eyJ….eyJ….…`(JWT) — `anon` / `service_role` | `eyJ` 패턴에 **걸림(치명)** | **2026년 말 폐기 예정** |

- **2025-11-01 이후 새로 만든 Supabase 프로젝트에는 legacy anon/service_role 키가 아예 없다.** 사내 발급 Storage 접속값도 `sb_publishable_…`(신형)이다 → **사내 절차대로 발급받아 쓰는 앱은 이 충돌을 겪지 않는다.**
- 그래서 **구형 JWT anon 키가 보인다는 것 자체가 신호**다 — 대개 **개인 프로젝트(2025-11 이전 생성)** 를 쓰던 앱이다. §10-2 의 DB/Storage·사내여부 판정을 먼저 하고, 그 결과를 우선 보고한다.

**안내(우선순위 순):**
1. **신형 키로 교체하세요** — 어차피 **2026년 말에 legacy 키가 폐기**되므로 지금 바꾸는 게 정답이다. Supabase 대시보드에서 발급하며 `anon` → `sb_publishable_…` 로 값만 바꾸면 되고 **RLS·권한은 동일하게 동작**한다(병행 지원 기간이라 점진 교체 가능). 신형 키는 JWT 가 아니라 **SEC-07 도 자연히 사라진다.**
2. (교체가 당장 어려우면) **설정값(env)으로 빼면 통과한다** — `.env` 는 `.gitignore` 대상이라 엔진이 아예 읽지 않고(`scanner.ts` gitDeployableSet), 배포 시 빌드 변수로 주입돼 동작은 그대로다. **이건 보안 조치가 아니라 임시 우회**임을 그대로 말한다.
- **검토가 SEC-07 을 오탐으로 강등하지는 않는다.** `service_role` 키(RLS 를 통째 우회하는 **진짜 치명**)와 JWT 겉모양이 같아, 강등을 허용하면 진짜 시크릿이 조용히 통과할 여지가 생긴다.
- **`"role":"service_role"` / `sb_secret_…` / `SUPABASE_SERVICE_ROLE_KEY` 에는 위 안내를 하지 않는다.** 그건 env 로 옮기는 것으로 끝나지 않고 **폐기·재발급** 대상이며, 브라우저 쪽 코드에 있으면 안 된다.

문구 예: *"이 값은 Supabase 의 **옛날 방식 공개키**예요. 위험한 비밀번호는 아니지만 **올해 말에 없어질 예정**이라, 새 방식 키(`sb_publishable_...`)로 바꾸시는 게 좋아요 — 값만 바꾸면 되고 동작은 그대로예요. 지금 자동 검사는 이 옛 키를 진짜 비밀키와 구분하지 못해서 배포를 막고 있어요."*

### 점검 신호 — DB 접근인가 Storage 접근인가 (이 구분이 이 절의 전부)
같은 `createClient()` 클라이언트가 DB·Storage 를 **둘 다** 쓴다. **클라이언트가 있다는 것만으로 판정하면 Storage 정상 사용까지 위반으로 잡는다(과탐).** 호출 지점을 봐야 한다.

| 무엇 | 신호 | 판정 |
|---|---|---|
| **DB 접근** | `.from('테이블')` · `.rpc(` · `.select(`/`.insert(`/`.update(`/`.delete(` 체인 · REST `/rest/v1/` | **위반** — `URL + anon key` 로 DB 를 쓰고 있다 |
| **Storage 접근** | `.storage.from(` · `/storage/v1/object/` · `getPublicUrl(`/`createSignedUrl(`/`.upload(` | **정상** — anon key 가 사내 운영 방식 |
| **사내 Postgres 접속** | `pg`/`postgres`/`psycopg`/Prisma 등으로 `postgresql://…pooler.supabase.com…` 접속, **서버사이드 코드에서** | **정상** — 이게 허용된 유일한 DB 방식 |

```bash
# ① DB 접근(위반 후보) — .from(/.rpc( 호출 지점
grep -rnoE '\.(from|rpc)\(' . --include='*.js' --include='*.jsx' --include='*.ts' --include='*.tsx' \
  --include='*.html' --include='*.vue' 2>/dev/null | grep -viE '/(node_modules|\.venv|dist|build)/' | head -20
# ② Storage 접근(정상) — 위 결과에서 .storage.from( 인 줄은 제외해야 한다
grep -rnoE '\.storage\.from\(|/storage/v1/object/' . --include='*.js' --include='*.jsx' --include='*.ts' \
  --include='*.tsx' --include='*.html' --include='*.vue' 2>/dev/null | grep -viE '/(node_modules|\.venv|dist|build)/' | head -20
# ③ project ref 수집 — **사내/사외를 여기서 판정하지 말 것.** 목록은 배포 서버가 갖는다.
#    찾은 값을 리포트에 적어 사용자가 확인하게만 한다(§ 위 "먼저 알아야 할 것").
grep -rnoE '[a-z0-9]{20}\.supabase\.co|[^:/@[:space:]]*\.[a-z0-9]{20}[:@]' . --include='*.js' --include='*.jsx' \
  --include='*.ts' --include='*.tsx' --include='*.html' --include='*.vue' --include='*.env*' --include='*.py' \
  2>/dev/null | grep -viE '/(node_modules|\.venv|dist|build)/' | head -20
```
- **`.from(` 은 Supabase 전용이 아니다** — 다른 라이브러리·자체 함수에도 흔하다. `@supabase/supabase-js` 로 만든 클라이언트 변수(`supabase.from(...)`)를 타고 있는지 확인하고, 아니면 세지 말 것(과탐).
- **한 앱에서 DB·Storage 를 같이 쓰면 DB 부분만 위반으로 잡는다.** "Supabase 를 쓴다" 가 아니라 "Supabase 로 **테이블을 읽고 쓴다**" 가 문제다.

### 판정 (severity·게이트) — **1순위는 "어떤 방식으로 DB 를 쓰나"**

| 상황 | 판정 | 배포 |
|---|---|---|
| **DB 를 `URL + 키` 방식으로 접근** (`.from(`/`.rpc(`/`/rest/v1/`) — **프로젝트 무관** | **치명** | **차단** |
| Firebase(Firestore/Auth/Storage)·기타 외부 DB 에 데이터 저장 | **치명** | **차단** (§10) |
| project ref 가 보이는데 사내 프로젝트가 아님 | **치명** | **차단** |
| **Postgres 접속(서버사이드)** 으로 DB | 문제 없음 | 통과 |
| **Storage** 를 `URL + publishable/anon key` 로 | 문제 없음 | 통과 |

#### ⭐ 방식으로 판정한다 — ref 목록이 없어도 개인 DB 는 잡힌다
**사내가 허용하는 DB 접근 방식은 Postgres 접속 하나뿐이다.** 그러므로 `URL + 키` 로 테이블을 읽고 쓰는 코드는 **어느 프로젝트에 붙어 있든 허용된 방식이 아니다** → **치명 → 배포 차단.**
- **이게 개인 Supabase 를 잡는 주 신호다.** 개인이 Supabase 를 쓰면 대개 `createClient(URL, anonKey)` + `.from('테이블')` 형태이므로, 프로젝트 목록을 몰라도 여기서 걸린다.
- **사내 프로젝트인데 이 방식을 쓰는 앱도 같이 막힌다.** 의도한 결과다 — 사내 정책이 "Postgres 접속만" 이므로 프로젝트가 사내인지와 무관하게 방식 자체가 위반이다. (사내로 옮기는 중인 앱도 여기서 멈춘다. 사정이 있으면 IT본부 예외 승인으로 푼다.)
- **그래서 검토는 ref 목록이 필요 없다.** 코드만 읽으면 되므로 사내 Supabase 프로젝트가 늘어도 이 규칙은 손댈 필요가 없다.

#### project ref 는 보이면 보조로 쓴다 — 추정으로 막지 않는다
`SUPABASE_URL`/`DATABASE_URL` 값이 **Coolify 설정값에만** 있으면 project ref 가 repo 어디에도 없다(**검토가 시키는 대로 값을 env 로 뺀 앱일수록 이 상태**이고, 엔진은 gitignore 된 파일을 아예 안 읽는다 — `scanner.ts` gitDeployableSet).
- **ref 를 못 찾았다는 이유로 치명을 만들지 않는다.** 안 보인다고 사외로 단정하면 정상 사내 앱이 막힌다.
- **사내 프로젝트 목록은 어디에도 없다**(프로젝트가 늘 때마다 고쳐야 하고, 안 고치면 정상 앱을 오차단한다). 발견한 ref 는 **리포트에 적어 사용자가 확인하게** 할 뿐, 그걸로 판정하지 않는다.
- 다만 **명백히 사외인 정황**(예: 신청서에 개인 Supabase 로 신고돼 있음, 코드 주석·README 에 개인 계정 명시)이 함께 보이면 치명으로 올려도 된다. **추정만으로는 올리지 않는다.**

#### finding 을 만들지 않는 경우 (과탐이 곧 신뢰 상실이다)
Storage 만 `URL + 키` 로 쓰거나, 서버사이드에서 Postgres 로 접속하는 코드는 **정상이다. 아무것도 올리지 않는다.**

### 🚫 이렇게 안내하지 말 것
- **"RLS 정책을 강화하세요" · "테이블 권한/정책을 점검하세요" 를 해법으로 제시하지 않는다.** RLS 는 "anon key 로 DB 를 계속 쓴다" 는 전제 위의 완화책이고, 사내 정책은 **그 전제 자체를 허용하지 않는다.** 해법은 언제나 **"DB 호출을 서버사이드 Postgres 접속으로 옮긴다"** 다.
- **anon key 를 env 로 빼는 것으로 「DB 위반이 해결됐다」고 말하지 않는다** — 그건 엔진 오탐(SEC-07)을 푼 것뿐이고, **브라우저에서 DB 를 부른다는 구조는 그대로**다. 둘은 별개 항목이니 각각 보고한다. (`deploy-fix` 가 키를 빈 값으로 만들어 "치명 해소" 해도 구조는 그대로 — §10 전환 과도기 절과 같은 함정.)
- Storage 를 DB 와 같이 묶어 "Supabase 를 걷어내세요" 라고 하지 않는다(Storage 는 정상 방식이다).

### 대체 안내(쉬운 우리말) — 두 경우를 섞어 쓰지 말 것

**(A) 사외 프로젝트 = 치명·차단인 경우** — "배포가 막혔다"를 분명히 하고, 무엇을 해야 풀리는지까지 준다:
> "이 앱은 **회사 밖 데이터 저장소**에 데이터를 두고 있어요. 회사 자료가 사외에 쌓이게 돼서 **사내 서버에는 이대로 올릴 수 없어요**(배포가 막혀요).
> 사내에서 쓰는 **데이터베이스와 파일 저장소를 발급**받아 옮겨야 해요 — **신청은 AI추진팀**에 하시면 되고, 방법은 여기 정리돼 있어요: https://ai-library.hub.fursys.com/guides/data-db/supabase
> 옮기고 나서 다시 검토하면 배포할 수 있어요."
- 어디서 외부 저장소를 쓰는지(파일·줄)를 짚어 준다. **"외부에 그대로 두고 쓰는 방법"은 절대 안내하지 않는다.**

**(B) DB 를 `URL + 키` 로 쓰는 경우 = 치명·차단** — 무엇을 해야 풀리는지까지 준다:
> "이 앱은 **데이터베이스를 브라우저에서 직접**(주소 + 공개키 방식) 쓰고 있어서 **사내 서버에 올릴 수 없어요.**
> 사내에서는 데이터베이스를 이렇게 쓰지 않아요. **접속정보(Postgres)** 를 발급해 드리고, 앱의 **서버 쪽 코드에서** 그 접속정보로 연결하는 방식만 허용해요.
> 데이터를 읽고 쓰는 부분(`아래 위치`)을 **서버 쪽(API)으로 옮기고** 화면은 그 API 를 부르도록 바꿔 주세요. 접속정보는 배포할 때 넣어 드릴게요(값을 코드에 적지 마세요).
> **파일 저장(이미지·첨부) 기능은 지금 방식 그대로 두셔도 돼요** — 사내도 파일 저장은 주소 + 공개키 방식으로 쓰고 있어요.
> 사내 데이터베이스 발급 신청은 **AI추진팀**: https://ai-library.hub.fursys.com/guides/data-db/supabase"
- DB 호출 위치(파일·줄)를 짚어 준다. **Storage 호출 위치는 짚지 않는다**(정상이므로 불필요한 불안만 준다).
- **"조금만 고치면 된다"는 인상을 주지 않는다** — 화면에서 직접 부르던 걸 서버로 옮기는 일이라 앱 구조가 바뀐다. 다만 **파일 저장은 그대로**라는 점은 꼭 같이 말해 준다(전부 뜯어고쳐야 한다고 오해하기 쉽다).

---

## 10-3. 주제별 데이터(Datalink · Snowflake) 앱 — 열람자 쿠키 전달 · 배포용 키 · 직접 접속 금지 (dmpolicy)

> 사내 주제별 데이터(Snowflake 의 재고 DM 등)는 **Datalink 를 거쳐서만** 조회한다. 앱은 Snowflake 계정을 갖지 않는다.
> 앱이 보여 주는 행은 **앱을 연 사람(열람자)의 소속 법인** 것만이어야 하고, 그 판정은 Datalink 가 **열람자 쿠키**(AI Playground 가 앱 열기 때 심는 `__hub_session`)로 한다.
> 그래서 이 절의 실무는 세 가지다 — ① Datalink 를 부르는 앱이 **열람자 쿠키 값을 넘기는지**, ② **서명 없는 헤더(`X-Auth-User-*`)로 열람자를 대신하지 않는지**, ③ **Snowflake 에 직접 붙거나 개인 조회 키를 코드에 두지 않는지**.

### 구조 (앱이 지켜야 하는 것)
| 것 | 내용 |
|---|---|
| 조회 주소 | 환경변수 `DATALINK_QUERY_URL`(Datalink `/api/query`) 로 **서버 코드에서** `POST { sql, limit }` |
| 헤더 3개 | `X-DM-App-Key` = 환경변수 `DATALINK_APP_KEY`(배포용 키, 배포 때 넣어 줌) · `X-DM-Viewer-Token` = 브라우저 요청 Cookie 의 `__hub_session`(없으면 `__hub_slack_session`) 값 · `X-DM-App` = 앱 이름 |
| 열람자 쿠키 | HttpOnly 라 브라우저 JS 로는 못 읽는다 → 조회는 반드시 서버 쪽(API route · 백엔드)에서. `X-Auth-User-Id` 같은 헤더는 서명이 없어 **표시용**으로만 쓰고 열람자 증명 · 조회 조건에 쓰지 않는다 |
| 내 PC 개발 | `DATALINK_PERSONAL_KEY`(본인 개인 조회 키) + `Authorization: Bearer` + `X-DM-Via: APP_DEV`. **배포본에는 넣지 않는다**(scope local) |
| 금지 | `snowflake-sdk` · `snowflake-connector-python` 등 Snowflake 직접 접속, 개인 조회 키 `dmk_…` 하드코딩, 조회 결과를 앱 DB · 파일에 쌓아 두고 돌려 쓰기 |

### 점검 신호
> **원칙: 고정값으로만 찾는다.** 사용자가 이름을 짓는 것(환경변수 이름 · 조회 주소 호스트)은 찾는 기준으로 쓰지 않고 보조로만 쓴다.
> 고정값 = Datalink 가 읽는 헤더 이름(`X-DM-App-Key` · `X-DM-Viewer-Token` · `X-DM-App` · `X-DM-Via`, Datalink `dmAuth.js`) · 열람자 쿠키 이름(`__hub_session` · `__hub_slack_session`, AI Playground 인증 서버) · AI Playground 가 넣는 헤더(`X-Auth-User-*` 7개) · 개인 조회 키 모양(`dmk_` + 영문·숫자 32자, Datalink `keys.js`) · Snowflake 공식 패키지 · 드라이버 이름과 `snowflakecomputing.com`.
```bash
E='--exclude-dir={node_modules,.venv,venv,dist,build,.next,.git,out,coverage,.fursys-deploy-hub}'
D="--exclude='*.md' --exclude='*.mdx' --exclude='*.rst'"   # 문서 제외 — ⑦(키 값)만 문서까지 본다
# ① Datalink 를 부르는 앱인가 — 헤더 이름(고정값). 환경변수 이름 DATALINK_QUERY_URL 은 보조
eval grep -rnIiE "'X-DM-(App-Key|Viewer-Token|App|Via)'" . $E $D 2>/dev/null | head
eval grep -rnIE "'DATALINK_QUERY_URL'" . $E $D 2>/dev/null | head
# ② 열람자 쿠키 전달 — ①이 있으면 반드시 있어야 한다
eval grep -rnIiE "'__hub_(slack_)?session|X-DM-Viewer-Token'" . $E $D 2>/dev/null | head
# ③ 서명 없는 헤더를 열람자로 쓰는가 — AI Playground 가 넣는 7개 전부(Id · Name · Company · Company-Name · Dept · Dept-Name · Platform)
eval grep -rnIiE "'X-Auth-User-'" . $E $D 2>/dev/null | head
# ④ Snowflake 직접 접속 — 공식 패키지 · 드라이버 · 접속 주소(파일 종류 제한 없음: requirements.txt · pyproject.toml · pom.xml · go.mod 포함)
eval grep -rnIiE "'snowflake-sdk|snowflake[.-](connector|snowpark|sqlalchemy)|snowflake://|jdbc:snowflake|net\.snowflake|gosnowflake|snowflakedb|snowflakecomputing\.com'" . $E $D 2>/dev/null | head
# ⑤ 브라우저에서 Datalink 를 부르는가 — ①에 걸린 파일이 브라우저에서 실행되는 코드인지 본다(변수 이름 무관)
#    브라우저 코드 = API route · 서버 파일 밖의 화면 코드: Next pages/*(api 제외) · 'use client' 컴포넌트 · components/ · public/*.js · Vite/CRA 의 src/*
#    같이 볼 것: 화면용 설정값(NEXT_PUBLIC_* · VITE_* · REACT_APP_* · PUBLIC_*) 아무거나가 X-DM-* 헤더 값이나 조회 주소로 쓰이는지
eval grep -rnIE "'(NEXT_PUBLIC|VITE|REACT_APP|PUBLIC)_[A-Z0-9_]+'" . $E $D 2>/dev/null | head -30
# ⑥ 조회 결과 저장 (알림만) — Datalink 응답 rows 를 INSERT · writeFile · localStorage 에 쌓는 코드
# ⑦ 개인 조회 키 값 — 파일 종류를 가리지 않는다. 걸린 파일마다 git 에서 빠지는 파일인지 확인한다
eval grep -rnoIE "'\bdmk_[A-Za-z0-9]{32}\b'" . $E 2>/dev/null | head
#    → git 저장소면 `git check-ignore -q <파일>` 이 성공하는 파일(.env.local 등)만 제외. 저장소가 아니면 .gitignore 의 패턴으로 판단
```
- **①·④·⑦ 이 모두 없으면** 이 절은 끝(주제별 데이터 앱이 아니다). 아무것도 올리지 않는다. ④(Snowflake 직접)·⑦(키 값)은 ① 없이도 판정한다 — Datalink 를 안 거치는 앱이 바로 ④ 이고, 키만 적혀 있어도 ⑦ 이다.
- ①은 **헤더 이름**으로 본다. `DATALINK_QUERY_URL` 만 있고 헤더가 없으면 이름만 우연히 같은 앱일 수 있으니 코드를 열어 Datalink 호출인지 확인한다. 반대로 주소 변수 이름이 `DATALINK_URL` 이든 무엇이든 헤더가 있으면 Datalink 앱이다.
- ②는 **파일 이름이 아니라 호출 지점**을 본다 — `X-DM-App-Key` 를 보내는 그 요청에 `X-DM-Viewer-Token` 이 같이 실리는지. 다른 파일에 문자열만 있고 요청에는 안 붙으면 "없음"이다.
- ⑤는 **변수 이름이 아니라 실행 위치**로 본다. `NEXT_PUBLIC_DATALINK_KEY` · `VITE_API_TOKEN` 처럼 이름에 `DM_` 이 없어도, 그 값이 `X-DM-App-Key` 로 쓰이거나 브라우저 코드가 X-DM-* 헤더를 붙여 직접 조회하면 위반이다.
- ⑦은 **값의 모양**으로만 판정한다. Datalink 는 개인 조회 키를 항상 `dmk_` + 영문·숫자 32자로 만들고 다른 모양은 받지 않는다. 그래서 `MY_KEY=dmk_…` · `DATALINK_TOKEN=dmk_…` 처럼 이름이 달라도, 아직 커밋 전이어도 같은 판정이다. 제외는 `.gitignore` 로 빠지는 내 PC 전용 파일(`.env.local` 등) 하나뿐이다.
- ③은 `X-Auth-User-*` 를 화면에 보여 주는 것(표시용)은 정상이다. **어느 헤더든(이름 · 부서 · Platform 포함) `X-DM-Viewer-Token` 값으로 넣거나, 사업장 · 법인 · 담당자 WHERE 조건을 이 값으로 만들면** 위반이다.

### 판정 (severity · 게이트)
| 상황 | 판정 | 배포 | 자동수정 |
|---|---|---|---|
| ① 있음 · ② 없음 — 열람자 쿠키 없이 Datalink 호출 | **치명**(배포하면 모든 조회 거부 — 화면이 항상 빔) | **차단** | `sec-llm` + aiPrompt(아래 A) |
| ③ 서명 없는 `X-Auth-User-*`(7개 중 어느 것이든) 값을 열람자 토큰 · 조회 조건으로 사용 | **치명**(Datalink 가 거부 — 화면이 항상 빔. 조회 조건이면 조작 가능) | **차단** | `sec-llm` + aiPrompt(아래 A) |
| ⑤ 브라우저에서 실행되는 코드가 Datalink 를 직접 부름 — X-DM-* 헤더를 붙이거나, 화면용 설정값(`NEXT_PUBLIC_*` · `VITE_*` 등, **이름 무관**)을 배포용 키 · 조회 주소로 씀 | **치명**(배포용 키 노출 · 열람자 쿠키를 못 실어 화면이 빔) | **차단** | `sec-llm` + aiPrompt(아래 B) |
| ④ Snowflake 직접 접속(공식 패키지 · 드라이버 — `snowflake-sdk` · `snowflake-connector-python` · Snowpark · SQLAlchemy · JDBC · Go — 또는 계정 주소) | **치명** | **차단** | 안내만(구조 변경 — aiPrompt null) |
| ⑦ 개인 조회 키 **값**(`dmk_` + 영문·숫자 32자)이 git 에 올라가거나 배포에 실리는 파일에 있음 — 코드 · `.env.example` · README · json · yaml 등 **어느 파일이든**. **변수 이름 · 커밋 여부는 보지 않는다**(이름은 사용자가 마음대로 짓고, 커밋 전 검사가 보통 순서라 '커밋됨' 조건은 빠져나간다) | **치명**(시크릿) | **차단** | 값 제거(aiPrompt C) + **키 재발급 안내**(Datalink > 내 계정) — `inGitHistory` 면 강등 금지 |
| ⑥ 조회 결과를 앱 DB · 파일에 저장 | **낮음**(알림) | 통과 | 없음 — 리포트에 "획득한 데이터의 보안 · 관리 책임은 앱 담당자에게 있다(정보 보안 서약서)" 한 줄 |
| `X-DM-App`(앱 이름) 없음 | **낮음** | 통과 | aiPrompt 선택(헤더 한 줄 추가) |

### finding 을 만들지 않는 경우
- Datalink 를 부르지 않는 앱(① 없음). fgdw 직접 접속 앱은 §2.3(fgdw 치환) 영역이지 이 절이 아니다.
- `X-Auth-User-*` 를 화면 표시(열람자 이름 · 법인명)에만 쓰는 것.
- 서버 코드가 개인 조회 키를 **환경변수에서 읽기만 하는 것**(개발 모드 분기 — 변수 이름은 무엇이든). `dmk_` 값이 파일에 적혀 있을 때만 잡는다(⑦).
- `.gitignore` 로 빠지는 파일(`.env.local` 등)에 있는 `dmk_` 값 — 내 PC 개발용 정상 위치다.

### aiPrompt 템플릿 (deploy-fix 가 그대로 적용한다)
- **A. 열람자 쿠키 전달 누락 · 서명 없는 헤더 사용**: "Datalink 조회(`DATALINK_QUERY_URL` 로 POST) 를 보내는 서버 코드에서, 브라우저 요청의 Cookie 헤더에서 `__hub_session`(없으면 `__hub_slack_session`) 값을 꺼내 `X-DM-Viewer-Token` 헤더로 함께 보내라. 값이 없으면 조회하지 말고 401 과 '열람자 정보가 없습니다. AI Playground 에서 앱을 열어 주세요.' 를 돌려준다. `X-Auth-User-Id` · `X-Auth-User-Company` 값은 열람자 토큰이나 조회 조건에 쓰지 않는다(표시용만). `X-DM-App-Key` 는 환경변수 `DATALINK_APP_KEY`, `X-DM-App` 은 앱 이름으로 같이 보낸다. 조회 호출은 서버 쪽(API route) 에서만 한다."
- **B. 브라우저에서 조회 주소 · 키 사용**: "배포용 키 · 조회 주소를 담은 화면용 설정값(`NEXT_PUBLIC_*`/`VITE_*`/`REACT_APP_*` — 이름이 무엇이든)을 없애고 서버 전용 환경변수 `DATALINK_APP_KEY` · `DATALINK_QUERY_URL` 로 바꿔라. Datalink 호출을 서버 API route 로 옮기고, 화면은 그 API 를 same-origin 으로 부르게 한다(쿠키는 HttpOnly 라 브라우저에서는 어차피 못 읽는다). 템플릿 A 의 헤더 3개를 서버에서 붙인다."
- **C. 개인 조회 키 제거**: "git 에 올라가는 모든 파일(코드 · `.env.example` · README 등)에서 `dmk_` 로 시작하는 값을 지워라(변수 이름이 무엇이든). 코드는 그 값을 환경변수에서 읽게 하고, `.env.example` 에는 같은 변수 이름으로 값 없는 주석 줄만 남긴다(내 PC 전용, 배포본 제외). 실제 키는 git 에 올라가지 않는 `.env.local` 에만 둔다. 키는 Datalink > 내 계정 > Claude Code 키 발급에서 **재발급**해야 한다(노출된 키는 무효 처리)."

### 🚫 이렇게 안내하지 말 것
- "앱에서 법인별로 필터를 걸어 주세요" — 행 제한은 Datalink · Snowflake 가 열람자 기준으로 건다. 앱이 WHERE 로 거르는 것은 해법이 아니다.
- "`X-Auth-User-Company` 로 조회 조건을 만드세요" — 서명이 없어 조작 가능하다.
- "Snowflake 계정을 발급받아 직접 붙으세요" — 앱에는 Snowflake 계정을 주지 않는다.

### 대체 안내(쉬운 우리말)
**(A) 열람자 쿠키를 안 넘기는 경우(치명 · 차단)**
> "이 앱은 회사 데이터(Datalink)를 조회하는데, **누가 보고 있는지(열람자)** 를 함께 보내지 않고 있어요. 이대로는 Datalink 가 모든 조회를 거부해서 **화면이 비기 때문에 배포를 막았어요**.
> AI Playground 가 앱을 열 때 넣어 주는 로그인 쿠키(`__hub_session`) 값을 서버 코드에서 꺼내 조회할 때 같이 보내면 돼요. `/deploy-fix` 로 자동으로 고칠 수 있어요."

**(B) Snowflake 에 직접 붙는 경우(치명 · 차단)**
> "이 앱은 **데이터 창고(Snowflake)에 직접** 접속하고 있어요. 사내에서는 앱에 창고 계정을 주지 않고, **Datalink 를 거쳐** 조회하는 방식만 허용해요(그래야 보는 사람 소속에 맞게 자료가 걸러져요).
> 조회 부분을 Datalink 조회 주소(`DATALINK_QUERY_URL`)로 바꿔 주세요. 배포할 때 주소와 키는 넣어 드려요. 방법은 Datalink 의 Claude Code 안내문 '배포 앱을 만들 때' 에 있어요."
