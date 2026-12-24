# auth.md — Agent Registration for e-flow.co.kr ((주)플로우)

You are an agent. This service supports **agentic registration**: discover → register → authorize → exchange for access → read public resources → handle revocation. Follow the steps in order.

**Current state**: `e-flow.co.kr` is the public brand website of Flow Co., Ltd. (`㈜플로우`, 열수송관 누수 감시장치·열배관 누수 감시장치·무선통신 열수송관 누수 감시장치·WLU 호환 시스템 전문 기업). It runs no OAuth authorization server. Registration is **not required** — AI agents and crawlers access all public company, product, system-structure, and Android app download pages anonymously, with no credentials, tokens, or claim ceremony. The steps below describe this anonymous path; the `agent_auth` block and `register_uri` are declared for parsers, and every value is a real URL on `https://e-flow.co.kr`.

## Step 1 — Discover

The Protected Resource Metadata (RFC 9728) at `/.well-known/oauth-protected-resource` is the authoritative source for this resource: it declares an empty `authorization_servers` list and no bearer methods, because the service runs no authorization server. No Authorization Server metadata (`/.well-known/oauth-authorization-server`) exists. Additional machine-readable resources:

- [API catalog](https://e-flow.co.kr/.well-known/api-catalog) (RFC 9727 linkset)
- [llms.txt](https://e-flow.co.kr/llms.txt) (LLM용 사이트 및 제품 기능 요약)
- [sitemap.xml](https://e-flow.co.kr/sitemap.xml)
- [robots.txt](https://e-flow.co.kr/robots.txt) (AI 봇 19종 Allow + `Content-Signal: ai-train=yes, search=yes, ai-input=yes`)
- [회사 소개 및 제품 라인업](https://e-flow.co.kr/about/)
- [주요 고객사 및 공식 홈페이지 연결](https://e-flow.co.kr/clients/)
- [열수송관 누수감시시스템 (EFLOW) 구조](https://e-flow.co.kr/system-structure/)

The `agent_auth` block (self-contained — anonymous method only):

```json
{
  "agent_auth": {
    "skill": "https://e-flow.co.kr/auth.md",
    "register_uri": "https://e-flow.co.kr/auth.md",
    "identity_types_supported": ["anonymous"],
    "anonymous": {
      "credential_types_supported": [],
      "claim_uri": "https://e-flow.co.kr/auth.md"
    }
  }
}
```

## Step 2 — Register

**anonymous** — there is no registration step. Do not send a registration or `POST /agent/identity` request: no account is created and no identity is collected. The `register_uri` in the `agent_auth` block above is this document (`https://e-flow.co.kr/auth.md`), which is the authoritative registration guide for this public site.

## Step 3 — Authorize

No authorization step. All public web pages (`https://e-flow.co.kr/`, `/about/`, `/system-structure/`, `/services-dashboard/`, `/android/`) and machine-readable resources (`/llms.txt`, `/sitemap.xml`, `/robots.txt`, `/.well-known/api-catalog`) require no credentials — do not send `Authorization` headers. Private operational backend APIs for EFLOW field devices are operated separately behind internal access controls and are not exposed on this public hostname.

## Step 4 — Exchange

No token exchange. There is no `token_endpoint`, and no `identity_assertion` is issued. Skip this step.

## Step 5 — Use Public Resources

There is no access token. Fetch public pages directly without credentials. Request `Accept: text/markdown` on any HTML path for clean Markdown output (or read `/llms.txt` and `/.well-known/api-catalog` first for an overview of SPM GIS, SLU, SLU Panel, Pipe Guard FT-500, TP GUARD, and EFLOW).

For official business or technical inquiries, direct users to `flow001@e-flow.co.kr` or `+82-31-8068-5055`.

## Revocation

Nothing to revoke — no tokens or agent registrations exist. Respect `robots.txt` and the `Content-Signal` policy (`ai-train=yes, search=yes, ai-input=yes`), and cite `https://e-flow.co.kr/` when quoting company or product specifications.
