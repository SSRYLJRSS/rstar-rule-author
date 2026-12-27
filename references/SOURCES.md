# 来源与校验和（SOURCES）

本文件由仓库 `scripts/package_rule_skill.py` 生成；不修改任何规范或示例字节。

- `references/rule-pack-v1.md` ← `docs/rules/rule-pack-v1.md`（逐字节原样复制，无头注）
- `references/rule-pack-v1.sha256` ← `docs/rules/rule-pack-v1.sha256`（逐字节原样复制；校验和文件名 `rule-pack-v1.md`，SHA-256 `ba60be4f2a1593efda6061573a6d3264d7d04bcd7ae1d938fe3e3d824c44ec1b`）
- `examples/` ← `docs/rules/examples/`（逐字节复制）
- `test-vectors/` ← `docs/rules/test-vectors/`（逐字节复制）
- `v2/rule-pack-v2.md` ← `docs/rules/v2/rule-pack-v2.md`（逐字节原样复制，无头注）
- `v2/rule-pack-v2.sha256` ← `docs/rules/v2/rule-pack-v2.sha256`（逐字节原样复制；校验和文件名 `rule-pack-v2.md`，SHA-256 `84a2816b5de7d355246d942c9205cc1e692ed6bd44632a1bd2788d6beb6fcd89`）
- `v2/examples/`、`v2/test-vectors/`、`v2/references/` ← `docs/rules/v2/`（逐字节复制）
- `scripts/` ← `skills/rstar-rule-author/scripts/`（逐字节复制，唯一实现）
- `templates/` ← `skills/rstar-rule-author/templates/`（逐字节复制）
- `fixtures/` ← `skills/rstar-rule-author/fixtures/`（逐字节复制；含 android-rstar-skill-lab 合成 App 源码/构建说明/场景清单/canonical 规则）
- `references/` 教程等 ← `skills/rstar-rule-author/references/`（仅改写指向 `docs/rules/` 的链接为包内本地相对路径）
- `SKILL.md` ← `skills/rstar-rule-author/` 的仓库源 Skill 说明（打包时改名为包内入口 `SKILL.md`；仅改写指向 `docs/rules/` 的链接为包内本地相对路径）
- `VERSION` ← `skills/rstar-rule-author/VERSION`
- `LICENSE` ← 仓库根 `LICENSE`（逐字节原样复制，MITNC-1.0）
- `QUICKSTART.md` ← `docs/skills/quick-start.md`（仅改写相对链接为包内路径或仓库地址）
- `README.md`（由打包器生成的包内导航，不复制仓库其他 README）

`SHA256SUMS` 覆盖包内除自身外的全部文件（路径相对 `rstar-rule-author/` 根目录，格式为 `<sha256>  <path>`）；在包根目录运行 `sha256sum -c SHA256SUMS` 校验。

## SkillHub 变体

本目录由 `scripts/package_skillhub.py` 在发布包副本上生成：仅在此副本的 `SKILL.md` frontmatter 注入 `slug`/`version`/`displayName`/`summary`/`license`/`homepage`/`tags`（仓库源说明文件不含平台字段），并按最终内容重算 `SHA256SUMS`。
