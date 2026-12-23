# sandbox_telemetry_parse — 2026-12-23 02:28:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8116697 lines=17614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7917 |
| `process_role_sample` | 7917 |
| `store_fuse_start` | 1768 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7917} |
| `chromeGpuPssKb` | {'int': 7917} |
| `chromeOtherPssKb` | {'int': 7917} |
| `chromeProcesses` | {'int': 7917} |
| `chromeProfiles` | {'int': 7917} |
| `chromeRendererMaxPssKb` | {'int': 7917} |
| `chromeRendererPssKb` | {'int': 7917} |
| `chromeRenderers` | {'int': 7917} |
| `chromeTabs` | {'int': 7917} |
| `chromeTabsProbedProfiles` | {'int': 7917} |
| `chromeUtilityPssKb` | {'int': 7917} |
| `desktopPssKb` | {'int': 7917} |
| `hostPssKb` | {'int': 7917} |
| `kind` | {'str': 7917} |
| `memAvailableKb` | {'int': 7917} |
| `memTotalKb` | {'int': 7917} |
| `otherPssKb` | {'int': 7917} |
| `processes` | {'int': 7917} |
| `pssFallbackProcesses` | {'int': 7917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7917} |
| `boundedLogPssKb` | {'int': 7917} |
| `boxNodeOtherPssKb` | {'int': 7917} |
| `cookiePersistPssKb` | {'int': 7917} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7917} |
| `execDaemonWindowProcesses` | {'int': 7917} |
| `execDaemonWindowPssKb` | {'int': 7917} |
| `kind` | {'str': 7917} |
| `playwrightServerPssKb` | {'int': 7917} |
| `playwrightWorkerPssKb` | {'int': 7917} |
| `sandHostPssKb` | {'int': 7917} |
| `sessionSyncPssKb` | {'int': 7917} |
| `supervisorPssKb` | {'int': 7917} |
| `uaGovernorPssKb` | {'int': 7917} |
| `unrecognizedNodeProcesses` | {'int': 7917} |
| `unrecognizedNodePssKb` | {'int': 7917} |
| `webBotAuthPssKb` | {'int': 7917} |
| `windowRouterPssKb` | {'int': 7917} |
| `xfcePanelPssKb` | {'int': 7917} |
| `xvfbPssKb` | {'int': 7917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1768} |
| `kind` | {'str': 1768} |
| `source` | {'str': 1768} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
