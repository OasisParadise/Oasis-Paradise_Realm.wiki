O
oasisparadiserealm
[Dashboard](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd)
[API Keys](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/api-keys)
[Models](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/models)
[Usage](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/usage)
[Logs](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/logs)
API
[Code](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/build)
[Chat](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/chat)
[Image](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/image)
[Video](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/video)
[Voice Agents](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/voice/agents)
[Voice](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/voice/text-to-speech)
[Storage](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/collections)
[Batches](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/batches)
Platforms
[Grok Business](https://grok.com/?_s=team-overview&teamId=c0e15ca6-0fb4-48c6-a414-dbf61400c0dd)
[Add credits](https://console.x.ai/team/c0e15ca6-0fb4-48c6-a414-dbf61400c0dd/settings/billing)
Code API
Grok 4.6
Latest
Our flagship model that was built for long-horizon agentic coding and real-world knowledge work.

API Usage Examples
Code review
Slack bot
REST API
Scheduled tasks
Setup
.github/workflows/grok-review.yml

name: grok-review
on: pull_request
jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: curl -fsSL https://x.ai/cli/install.sh | bash
      - run: grok -p "Review this PR for bugs" --always-approve
        env:
          XAI_API_KEY: ${{ secrets.XAI_API_KEY }}
          GH_TOKEN: ${{ github.token }} # lets grok post the review
Try Grok Build CLI
Result
grok-review-bot

requested changes

Off-by-one in pagination.ts: the last row is dropped on every page. Suggested fix below, regression test added.

Edit
src/api/pagination.ts:41
−1
+1
const end = start + pageSize - 1;
const end = start + pageSize;
Code | SpaceXAI Console