# sandbox_telemetry_parse — 2026-12-18 09:43:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5683651 lines=12326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5543 |
| `process_role_sample` | 5543 |
| `store_fuse_start` | 1230 |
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
| `chromeBrowserPssKb` | {'int': 5543} |
| `chromeGpuPssKb` | {'int': 5543} |
| `chromeOtherPssKb` | {'int': 5543} |
| `chromeProcesses` | {'int': 5543} |
| `chromeProfiles` | {'int': 5543} |
| `chromeRendererMaxPssKb` | {'int': 5543} |
| `chromeRendererPssKb` | {'int': 5543} |
| `chromeRenderers` | {'int': 5543} |
| `chromeTabs` | {'int': 5543} |
| `chromeTabsProbedProfiles` | {'int': 5543} |
| `chromeUtilityPssKb` | {'int': 5543} |
| `desktopPssKb` | {'int': 5543} |
| `hostPssKb` | {'int': 5543} |
| `kind` | {'str': 5543} |
| `memAvailableKb` | {'int': 5543} |
| `memTotalKb` | {'int': 5543} |
| `otherPssKb` | {'int': 5543} |
| `processes` | {'int': 5543} |
| `pssFallbackProcesses` | {'int': 5543} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5543} |
| `boundedLogPssKb` | {'int': 5543} |
| `boxNodeOtherPssKb` | {'int': 5543} |
| `cookiePersistPssKb` | {'int': 5543} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5543} |
| `execDaemonWindowProcesses` | {'int': 5543} |
| `execDaemonWindowPssKb` | {'int': 5543} |
| `kind` | {'str': 5543} |
| `playwrightServerPssKb` | {'int': 5543} |
| `playwrightWorkerPssKb` | {'int': 5543} |
| `sandHostPssKb` | {'int': 5543} |
| `sessionSyncPssKb` | {'int': 5543} |
| `supervisorPssKb` | {'int': 5543} |
| `uaGovernorPssKb` | {'int': 5543} |
| `unrecognizedNodeProcesses` | {'int': 5543} |
| `unrecognizedNodePssKb` | {'int': 5543} |
| `webBotAuthPssKb` | {'int': 5543} |
| `windowRouterPssKb` | {'int': 5543} |
| `xfcePanelPssKb` | {'int': 5543} |
| `xvfbPssKb` | {'int': 5543} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1230} |
| `kind` | {'str': 1230} |
| `source` | {'str': 1230} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5543 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
