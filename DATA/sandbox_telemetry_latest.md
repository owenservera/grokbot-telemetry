# sandbox_telemetry_parse — 2026-12-15 21:32:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2986773 lines=6540
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2913 |
| `process_role_sample` | 2913 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 2913} |
| `chromeGpuPssKb` | {'int': 2913} |
| `chromeOtherPssKb` | {'int': 2913} |
| `chromeProcesses` | {'int': 2913} |
| `chromeProfiles` | {'int': 2913} |
| `chromeRendererMaxPssKb` | {'int': 2913} |
| `chromeRendererPssKb` | {'int': 2913} |
| `chromeRenderers` | {'int': 2913} |
| `chromeTabs` | {'int': 2913} |
| `chromeTabsProbedProfiles` | {'int': 2913} |
| `chromeUtilityPssKb` | {'int': 2913} |
| `desktopPssKb` | {'int': 2913} |
| `hostPssKb` | {'int': 2913} |
| `kind` | {'str': 2913} |
| `memAvailableKb` | {'int': 2913} |
| `memTotalKb` | {'int': 2913} |
| `otherPssKb` | {'int': 2913} |
| `processes` | {'int': 2913} |
| `pssFallbackProcesses` | {'int': 2913} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2913} |
| `boundedLogPssKb` | {'int': 2913} |
| `boxNodeOtherPssKb` | {'int': 2913} |
| `cookiePersistPssKb` | {'int': 2913} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2913} |
| `execDaemonWindowProcesses` | {'int': 2913} |
| `execDaemonWindowPssKb` | {'int': 2913} |
| `kind` | {'str': 2913} |
| `playwrightServerPssKb` | {'int': 2913} |
| `playwrightWorkerPssKb` | {'int': 2913} |
| `sandHostPssKb` | {'int': 2913} |
| `sessionSyncPssKb` | {'int': 2913} |
| `supervisorPssKb` | {'int': 2913} |
| `uaGovernorPssKb` | {'int': 2913} |
| `unrecognizedNodeProcesses` | {'int': 2913} |
| `unrecognizedNodePssKb` | {'int': 2913} |
| `webBotAuthPssKb` | {'int': 2913} |
| `windowRouterPssKb` | {'int': 2913} |
| `xfcePanelPssKb` | {'int': 2913} |
| `xvfbPssKb` | {'int': 2913} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2913 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
