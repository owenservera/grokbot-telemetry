# sandbox_telemetry_parse — 2026-12-16 22:14:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4073800 lines=8872
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3972 |
| `process_role_sample` | 3972 |
| `store_fuse_start` | 918 |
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
| `chromeBrowserPssKb` | {'int': 3972} |
| `chromeGpuPssKb` | {'int': 3972} |
| `chromeOtherPssKb` | {'int': 3972} |
| `chromeProcesses` | {'int': 3972} |
| `chromeProfiles` | {'int': 3972} |
| `chromeRendererMaxPssKb` | {'int': 3972} |
| `chromeRendererPssKb` | {'int': 3972} |
| `chromeRenderers` | {'int': 3972} |
| `chromeTabs` | {'int': 3972} |
| `chromeTabsProbedProfiles` | {'int': 3972} |
| `chromeUtilityPssKb` | {'int': 3972} |
| `desktopPssKb` | {'int': 3972} |
| `hostPssKb` | {'int': 3972} |
| `kind` | {'str': 3972} |
| `memAvailableKb` | {'int': 3972} |
| `memTotalKb` | {'int': 3972} |
| `otherPssKb` | {'int': 3972} |
| `processes` | {'int': 3972} |
| `pssFallbackProcesses` | {'int': 3972} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3972} |
| `boundedLogPssKb` | {'int': 3972} |
| `boxNodeOtherPssKb` | {'int': 3972} |
| `cookiePersistPssKb` | {'int': 3972} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3972} |
| `execDaemonWindowProcesses` | {'int': 3972} |
| `execDaemonWindowPssKb` | {'int': 3972} |
| `kind` | {'str': 3972} |
| `playwrightServerPssKb` | {'int': 3972} |
| `playwrightWorkerPssKb` | {'int': 3972} |
| `sandHostPssKb` | {'int': 3972} |
| `sessionSyncPssKb` | {'int': 3972} |
| `supervisorPssKb` | {'int': 3972} |
| `uaGovernorPssKb` | {'int': 3972} |
| `unrecognizedNodeProcesses` | {'int': 3972} |
| `unrecognizedNodePssKb` | {'int': 3972} |
| `webBotAuthPssKb` | {'int': 3972} |
| `windowRouterPssKb` | {'int': 3972} |
| `xfcePanelPssKb` | {'int': 3972} |
| `xvfbPssKb` | {'int': 3972} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 918} |
| `kind` | {'str': 918} |
| `source` | {'str': 918} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3972 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
