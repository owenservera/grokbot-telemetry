# sandbox_telemetry_parse — 2026-12-18 20:37:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6121127 lines=13284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5970 |
| `process_role_sample` | 5970 |
| `store_fuse_start` | 1334 |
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
| `chromeBrowserPssKb` | {'int': 5970} |
| `chromeGpuPssKb` | {'int': 5970} |
| `chromeOtherPssKb` | {'int': 5970} |
| `chromeProcesses` | {'int': 5970} |
| `chromeProfiles` | {'int': 5970} |
| `chromeRendererMaxPssKb` | {'int': 5970} |
| `chromeRendererPssKb` | {'int': 5970} |
| `chromeRenderers` | {'int': 5970} |
| `chromeTabs` | {'int': 5970} |
| `chromeTabsProbedProfiles` | {'int': 5970} |
| `chromeUtilityPssKb` | {'int': 5970} |
| `desktopPssKb` | {'int': 5970} |
| `hostPssKb` | {'int': 5970} |
| `kind` | {'str': 5970} |
| `memAvailableKb` | {'int': 5970} |
| `memTotalKb` | {'int': 5970} |
| `otherPssKb` | {'int': 5970} |
| `processes` | {'int': 5970} |
| `pssFallbackProcesses` | {'int': 5970} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5970} |
| `boundedLogPssKb` | {'int': 5970} |
| `boxNodeOtherPssKb` | {'int': 5970} |
| `cookiePersistPssKb` | {'int': 5970} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5970} |
| `execDaemonWindowProcesses` | {'int': 5970} |
| `execDaemonWindowPssKb` | {'int': 5970} |
| `kind` | {'str': 5970} |
| `playwrightServerPssKb` | {'int': 5970} |
| `playwrightWorkerPssKb` | {'int': 5970} |
| `sandHostPssKb` | {'int': 5970} |
| `sessionSyncPssKb` | {'int': 5970} |
| `supervisorPssKb` | {'int': 5970} |
| `uaGovernorPssKb` | {'int': 5970} |
| `unrecognizedNodeProcesses` | {'int': 5970} |
| `unrecognizedNodePssKb` | {'int': 5970} |
| `webBotAuthPssKb` | {'int': 5970} |
| `windowRouterPssKb` | {'int': 5970} |
| `xfcePanelPssKb` | {'int': 5970} |
| `xvfbPssKb` | {'int': 5970} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1334} |
| `kind` | {'str': 1334} |
| `source` | {'str': 1334} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5970 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
