# sandbox_telemetry_parse — 2026-12-18 16:04:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5936613 lines=12879
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5790 |
| `process_role_sample` | 5790 |
| `store_fuse_start` | 1289 |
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
| `chromeBrowserPssKb` | {'int': 5790} |
| `chromeGpuPssKb` | {'int': 5790} |
| `chromeOtherPssKb` | {'int': 5790} |
| `chromeProcesses` | {'int': 5790} |
| `chromeProfiles` | {'int': 5790} |
| `chromeRendererMaxPssKb` | {'int': 5790} |
| `chromeRendererPssKb` | {'int': 5790} |
| `chromeRenderers` | {'int': 5790} |
| `chromeTabs` | {'int': 5790} |
| `chromeTabsProbedProfiles` | {'int': 5790} |
| `chromeUtilityPssKb` | {'int': 5790} |
| `desktopPssKb` | {'int': 5790} |
| `hostPssKb` | {'int': 5790} |
| `kind` | {'str': 5790} |
| `memAvailableKb` | {'int': 5790} |
| `memTotalKb` | {'int': 5790} |
| `otherPssKb` | {'int': 5790} |
| `processes` | {'int': 5790} |
| `pssFallbackProcesses` | {'int': 5790} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5790} |
| `boundedLogPssKb` | {'int': 5790} |
| `boxNodeOtherPssKb` | {'int': 5790} |
| `cookiePersistPssKb` | {'int': 5790} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5790} |
| `execDaemonWindowProcesses` | {'int': 5790} |
| `execDaemonWindowPssKb` | {'int': 5790} |
| `kind` | {'str': 5790} |
| `playwrightServerPssKb` | {'int': 5790} |
| `playwrightWorkerPssKb` | {'int': 5790} |
| `sandHostPssKb` | {'int': 5790} |
| `sessionSyncPssKb` | {'int': 5790} |
| `supervisorPssKb` | {'int': 5790} |
| `uaGovernorPssKb` | {'int': 5790} |
| `unrecognizedNodeProcesses` | {'int': 5790} |
| `unrecognizedNodePssKb` | {'int': 5790} |
| `webBotAuthPssKb` | {'int': 5790} |
| `windowRouterPssKb` | {'int': 5790} |
| `xfcePanelPssKb` | {'int': 5790} |
| `xvfbPssKb` | {'int': 5790} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1289} |
| `kind` | {'str': 1289} |
| `source` | {'str': 1289} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5790 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
