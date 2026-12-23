# GitPicker MCP

**GitHub MCP server with direct China-mainland connectivity.** Search repos, read source code, browse commits/branches/issues, and generate one-time direct download links for bundle zips and release assets — no proxy needed for AI clients in China.

**中国大陆直连的 GitHub MCP 服务器**：搜索仓库、读源码、浏览提交/分支/Issue、生成打包 zip 与 Release 附件的一次性直连下载链接——AI 客户端无需代理即可稳定使用 GitHub。

- **Endpoint**: `https://gitpicker.cn/mcp` (Streamable HTTP, stateless, POST only)
- **Protocol**: 2024-11-05 / 2025-03-26 / 2025-06-18 (auto-negotiated)
- **Auth**: read tools need **no auth**; write tools take a GitHub PAT via client headers (`Authorization: Bearer <PAT>`), forwarded only, never stored
- **Rate limit**: 60 req/min/IP
- **Price**: Free
- **Docs**: https://gitpicker.cn/docs/mcp
- **Web**: https://gitpicker.cn

## Quick Config

```json
{
  "mcpServers": {
    "gitpicker": {
      "url": "https://gitpicker.cn/mcp"
    }
  }
}
```

Works with Cursor, Trae, Claude, Cline, GPT, Copilot, and any MCP-compatible client.

## Tools (14)

| Tool | Description |
|---|---|
| `search_repos` | Search GitHub repos with full search syntax (`language:python stars:>1000`) |
| `search_code` | Code-level search with `repo:` / `path:` / `filename:` qualifiers |
| `get_repo` | Repo metadata: description, stars, forks, license, size, topics |
| `list_files` | File tree with sizes; `path_prefix` and glob filtering |
| `read_file` | Read text files, line-ranged (`start_line`/`end_line`), numbered output |
| `create_bundle_link` | Bundle 1–10 repos into one zip, one-time direct download link |
| `get_download_progress` | Live progress for a bundle download |
| `create_release_link` | Direct link for release assets / source zip (auto-latest tag) |
| `list_releases` | List releases & tags with notes |
| `get_commits` | Commit history per branch |
| `list_branches` | All branch names |
| `get_issues` | Open issues or PRs with labels & counts |
| `create_repo` / `create_or_update_file` / `delete_repo` | Optional write tools (PAT required, explicit confirm for deletes) |

## Why GitPicker

- **China direct**: hosted in mainland China — agents in China get stable GitHub access without proxies
- **Read-first & safe**: no clone, no write unless you opt in with your own PAT
- **Extras**: web UI at gitpicker.cn (search / trending / README browsing / badge API), plus `git clone https://gitpicker.cn/gh/<owner>/<repo>.git` acceleration

## Privacy

No query content stored. GitHub tokens are forwarded to github.com per-request and never persisted. Read operations never touch user credentials.

## License

© GitPicker. Service provided free of charge at gitpicker.cn.
