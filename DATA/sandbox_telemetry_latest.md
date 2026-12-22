# sandbox_telemetry_parse — 2026-12-22 16:37:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7721114 lines=16749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7533 |
| `process_role_sample` | 7533 |
| `store_fuse_start` | 1671 |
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
| `chromeBrowserPssKb` | {'int': 7533} |
| `chromeGpuPssKb` | {'int': 7533} |
| `chromeOtherPssKb` | {'int': 7533} |
| `chromeProcesses` | {'int': 7533} |
| `chromeProfiles` | {'int': 7533} |
| `chromeRendererMaxPssKb` | {'int': 7533} |
| `chromeRendererPssKb` | {'int': 7533} |
| `chromeRenderers` | {'int': 7533} |
| `chromeTabs` | {'int': 7533} |
| `chromeTabsProbedProfiles` | {'int': 7533} |
| `chromeUtilityPssKb` | {'int': 7533} |
| `desktopPssKb` | {'int': 7533} |
| `hostPssKb` | {'int': 7533} |
| `kind` | {'str': 7533} |
| `memAvailableKb` | {'int': 7533} |
| `memTotalKb` | {'int': 7533} |
| `otherPssKb` | {'int': 7533} |
| `processes` | {'int': 7533} |
| `pssFallbackProcesses` | {'int': 7533} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7533} |
| `boundedLogPssKb` | {'int': 7533} |
| `boxNodeOtherPssKb` | {'int': 7533} |
| `cookiePersistPssKb` | {'int': 7533} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7533} |
| `execDaemonWindowProcesses` | {'int': 7533} |
| `execDaemonWindowPssKb` | {'int': 7533} |
| `kind` | {'str': 7533} |
| `playwrightServerPssKb` | {'int': 7533} |
| `playwrightWorkerPssKb` | {'int': 7533} |
| `sandHostPssKb` | {'int': 7533} |
| `sessionSyncPssKb` | {'int': 7533} |
| `supervisorPssKb` | {'int': 7533} |
| `uaGovernorPssKb` | {'int': 7533} |
| `unrecognizedNodeProcesses` | {'int': 7533} |
| `unrecognizedNodePssKb` | {'int': 7533} |
| `webBotAuthPssKb` | {'int': 7533} |
| `windowRouterPssKb` | {'int': 7533} |
| `xfcePanelPssKb` | {'int': 7533} |
| `xvfbPssKb` | {'int': 7533} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1671} |
| `kind` | {'str': 1671} |
| `source` | {'str': 1671} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7533 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
