# SmartFlowSocial

An open-source Nostr publishing platform with optional managed hosting. Sign posts with your own
Nostr signer, then publish now or schedule them for later. The same application source runs on
[managed hosting](https://app.smartflow.social) and on infrastructure you operate.

| Project | Role |
| --- | --- |
| [SmartFlowSocial](https://github.com/smartflowsocial/smartflowsocial) | Core publishing, scheduling, and analytics application. |
| [Blossom](https://github.com/smartflowsocial/smartflowsocial-blossom) | Optional media gateway for authenticated uploads and object storage. |
| [Blastr](https://github.com/smartflowsocial/smartflowsocial-blastr) | Optional relay service that fans out signed events for entitled accounts. |

The core app handles Nostr publishing and read processing internally and uses PostgreSQL and Redis.
The self-hosted scheduler runs without Blossom, Blastr, or NostrMash. Configured read paths can
still query external relays and indexers.

- [Install the stable release](https://github.com/smartflowsocial/smartflowsocial/blob/main/docs/getting-started/installation.md)
- [Latest stable release](https://github.com/smartflowsocial/smartflowsocial/releases/latest)
- [Report a vulnerability privately](https://github.com/smartflowsocial/smartflowsocial/blob/main/SECURITY.md)
