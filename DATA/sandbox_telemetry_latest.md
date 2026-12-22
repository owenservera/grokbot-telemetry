# sandbox_telemetry_parse — 2026-12-22 03:07:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7175440 lines=15559
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7002 |
| `process_role_sample` | 7002 |
| `store_fuse_start` | 1543 |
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
| `chromeBrowserPssKb` | {'int': 7002} |
| `chromeGpuPssKb` | {'int': 7002} |
| `chromeOtherPssKb` | {'int': 7002} |
| `chromeProcesses` | {'int': 7002} |
| `chromeProfiles` | {'int': 7002} |
| `chromeRendererMaxPssKb` | {'int': 7002} |
| `chromeRendererPssKb` | {'int': 7002} |
| `chromeRenderers` | {'int': 7002} |
| `chromeTabs` | {'int': 7002} |
| `chromeTabsProbedProfiles` | {'int': 7002} |
| `chromeUtilityPssKb` | {'int': 7002} |
| `desktopPssKb` | {'int': 7002} |
| `hostPssKb` | {'int': 7002} |
| `kind` | {'str': 7002} |
| `memAvailableKb` | {'int': 7002} |
| `memTotalKb` | {'int': 7002} |
| `otherPssKb` | {'int': 7002} |
| `processes` | {'int': 7002} |
| `pssFallbackProcesses` | {'int': 7002} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7002} |
| `boundedLogPssKb` | {'int': 7002} |
| `boxNodeOtherPssKb` | {'int': 7002} |
| `cookiePersistPssKb` | {'int': 7002} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7002} |
| `execDaemonWindowProcesses` | {'int': 7002} |
| `execDaemonWindowPssKb` | {'int': 7002} |
| `kind` | {'str': 7002} |
| `playwrightServerPssKb` | {'int': 7002} |
| `playwrightWorkerPssKb` | {'int': 7002} |
| `sandHostPssKb` | {'int': 7002} |
| `sessionSyncPssKb` | {'int': 7002} |
| `supervisorPssKb` | {'int': 7002} |
| `uaGovernorPssKb` | {'int': 7002} |
| `unrecognizedNodeProcesses` | {'int': 7002} |
| `unrecognizedNodePssKb` | {'int': 7002} |
| `webBotAuthPssKb` | {'int': 7002} |
| `windowRouterPssKb` | {'int': 7002} |
| `xfcePanelPssKb` | {'int': 7002} |
| `xvfbPssKb` | {'int': 7002} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1543} |
| `kind` | {'str': 1543} |
| `source` | {'str': 1543} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7002 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
