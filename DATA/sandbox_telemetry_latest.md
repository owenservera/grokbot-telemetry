# sandbox_telemetry_parse — 2026-12-18 01:39:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5322513 lines=11550
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5189 |
| `process_role_sample` | 5189 |
| `store_fuse_start` | 1162 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5189} |
| `chromeGpuPssKb` | {'int': 5189} |
| `chromeOtherPssKb` | {'int': 5189} |
| `chromeProcesses` | {'int': 5189} |
| `chromeProfiles` | {'int': 5189} |
| `chromeRendererMaxPssKb` | {'int': 5189} |
| `chromeRendererPssKb` | {'int': 5189} |
| `chromeRenderers` | {'int': 5189} |
| `chromeTabs` | {'int': 5189} |
| `chromeTabsProbedProfiles` | {'int': 5189} |
| `chromeUtilityPssKb` | {'int': 5189} |
| `desktopPssKb` | {'int': 5189} |
| `hostPssKb` | {'int': 5189} |
| `kind` | {'str': 5189} |
| `memAvailableKb` | {'int': 5189} |
| `memTotalKb` | {'int': 5189} |
| `otherPssKb` | {'int': 5189} |
| `processes` | {'int': 5189} |
| `pssFallbackProcesses` | {'int': 5189} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5189} |
| `boundedLogPssKb` | {'int': 5189} |
| `boxNodeOtherPssKb` | {'int': 5189} |
| `cookiePersistPssKb` | {'int': 5189} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5189} |
| `execDaemonWindowProcesses` | {'int': 5189} |
| `execDaemonWindowPssKb` | {'int': 5189} |
| `kind` | {'str': 5189} |
| `playwrightServerPssKb` | {'int': 5189} |
| `playwrightWorkerPssKb` | {'int': 5189} |
| `sandHostPssKb` | {'int': 5189} |
| `sessionSyncPssKb` | {'int': 5189} |
| `supervisorPssKb` | {'int': 5189} |
| `uaGovernorPssKb` | {'int': 5189} |
| `unrecognizedNodeProcesses` | {'int': 5189} |
| `unrecognizedNodePssKb` | {'int': 5189} |
| `webBotAuthPssKb` | {'int': 5189} |
| `windowRouterPssKb` | {'int': 5189} |
| `xfcePanelPssKb` | {'int': 5189} |
| `xvfbPssKb` | {'int': 5189} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1162} |
| `kind` | {'str': 1162} |
| `source` | {'str': 1162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5189 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
