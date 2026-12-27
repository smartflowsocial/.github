# SmartFlowSocial

An open-source Nostr publishing platform with optional managed hosting. Sign posts with your own
Nostr signer, then publish now or schedule them for later. The same application source runs on
[managed hosting](https://app.smartflow.social) and [on infrastructure you operate](https://smartflow.social/self-host/).
The core application is dedicated to the public domain under the
[Unlicense](https://github.com/smartflowsocial/smartflowsocial/blob/main/LICENSE).

| Project | Role |
| --- | --- |
| [SmartFlowSocial](https://github.com/smartflowsocial/smartflowsocial) | Core publishing, scheduling, and analytics application. |
| [Blossom](https://github.com/smartflowsocial/smartflowsocial-blossom) | Optional media gateway for authenticated uploads and object storage. |
| [Blastr](https://github.com/smartflowsocial/smartflowsocial-blastr) | Optional relay service that fans out signed events for entitled accounts. |

The core app handles Nostr publishing and read processing internally and uses PostgreSQL and Redis.
Blossom and Blastr are optional deployments. For supported read paths, the application uses
public NostrMash and Primal Cache endpoints or queries configured relays directly.

- [Self-hosting options and platform qualification status](https://smartflow.social/self-host/)
- [Docker Compose installation guide](https://github.com/smartflowsocial/smartflowsocial/blob/main/docs/getting-started/installation.md)
- [Umbrel Community App Store](https://github.com/smartflowsocial/smartflowsocial-umbrel) and [official Umbrel submission](https://github.com/getumbrel/umbrel-apps/pull/6958)
- [Stable StartOS downloads](https://github.com/smartflowsocial/smartflowsocial-startos/releases/latest) and [sideloading instructions](https://github.com/smartflowsocial/smartflowsocial-startos#install-from-github-releases)
- [Latest stable release](https://github.com/smartflowsocial/smartflowsocial/releases/latest)
- [Report a vulnerability privately](https://github.com/smartflowsocial/smartflowsocial/blob/main/SECURITY.md)
