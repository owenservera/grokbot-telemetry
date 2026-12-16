# sandbox_telemetry_parse — 2026-12-16 16:28:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3809361 lines=8309
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3714 |
| `process_role_sample` | 3714 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 3714} |
| `chromeGpuPssKb` | {'int': 3714} |
| `chromeOtherPssKb` | {'int': 3714} |
| `chromeProcesses` | {'int': 3714} |
| `chromeProfiles` | {'int': 3714} |
| `chromeRendererMaxPssKb` | {'int': 3714} |
| `chromeRendererPssKb` | {'int': 3714} |
| `chromeRenderers` | {'int': 3714} |
| `chromeTabs` | {'int': 3714} |
| `chromeTabsProbedProfiles` | {'int': 3714} |
| `chromeUtilityPssKb` | {'int': 3714} |
| `desktopPssKb` | {'int': 3714} |
| `hostPssKb` | {'int': 3714} |
| `kind` | {'str': 3714} |
| `memAvailableKb` | {'int': 3714} |
| `memTotalKb` | {'int': 3714} |
| `otherPssKb` | {'int': 3714} |
| `processes` | {'int': 3714} |
| `pssFallbackProcesses` | {'int': 3714} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3714} |
| `boundedLogPssKb` | {'int': 3714} |
| `boxNodeOtherPssKb` | {'int': 3714} |
| `cookiePersistPssKb` | {'int': 3714} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3714} |
| `execDaemonWindowProcesses` | {'int': 3714} |
| `execDaemonWindowPssKb` | {'int': 3714} |
| `kind` | {'str': 3714} |
| `playwrightServerPssKb` | {'int': 3714} |
| `playwrightWorkerPssKb` | {'int': 3714} |
| `sandHostPssKb` | {'int': 3714} |
| `sessionSyncPssKb` | {'int': 3714} |
| `supervisorPssKb` | {'int': 3714} |
| `uaGovernorPssKb` | {'int': 3714} |
| `unrecognizedNodeProcesses` | {'int': 3714} |
| `unrecognizedNodePssKb` | {'int': 3714} |
| `webBotAuthPssKb` | {'int': 3714} |
| `windowRouterPssKb` | {'int': 3714} |
| `xfcePanelPssKb` | {'int': 3714} |
| `xvfbPssKb` | {'int': 3714} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3714 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
