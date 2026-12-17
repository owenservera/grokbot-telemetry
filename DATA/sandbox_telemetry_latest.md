# sandbox_telemetry_parse — 2026-12-17 04:02:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4344520 lines=9450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4236 |
| `process_role_sample` | 4236 |
| `store_fuse_start` | 968 |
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
| `chromeBrowserPssKb` | {'int': 4236} |
| `chromeGpuPssKb` | {'int': 4236} |
| `chromeOtherPssKb` | {'int': 4236} |
| `chromeProcesses` | {'int': 4236} |
| `chromeProfiles` | {'int': 4236} |
| `chromeRendererMaxPssKb` | {'int': 4236} |
| `chromeRendererPssKb` | {'int': 4236} |
| `chromeRenderers` | {'int': 4236} |
| `chromeTabs` | {'int': 4236} |
| `chromeTabsProbedProfiles` | {'int': 4236} |
| `chromeUtilityPssKb` | {'int': 4236} |
| `desktopPssKb` | {'int': 4236} |
| `hostPssKb` | {'int': 4236} |
| `kind` | {'str': 4236} |
| `memAvailableKb` | {'int': 4236} |
| `memTotalKb` | {'int': 4236} |
| `otherPssKb` | {'int': 4236} |
| `processes` | {'int': 4236} |
| `pssFallbackProcesses` | {'int': 4236} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4236} |
| `boundedLogPssKb` | {'int': 4236} |
| `boxNodeOtherPssKb` | {'int': 4236} |
| `cookiePersistPssKb` | {'int': 4236} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4236} |
| `execDaemonWindowProcesses` | {'int': 4236} |
| `execDaemonWindowPssKb` | {'int': 4236} |
| `kind` | {'str': 4236} |
| `playwrightServerPssKb` | {'int': 4236} |
| `playwrightWorkerPssKb` | {'int': 4236} |
| `sandHostPssKb` | {'int': 4236} |
| `sessionSyncPssKb` | {'int': 4236} |
| `supervisorPssKb` | {'int': 4236} |
| `uaGovernorPssKb` | {'int': 4236} |
| `unrecognizedNodeProcesses` | {'int': 4236} |
| `unrecognizedNodePssKb` | {'int': 4236} |
| `webBotAuthPssKb` | {'int': 4236} |
| `windowRouterPssKb` | {'int': 4236} |
| `xfcePanelPssKb` | {'int': 4236} |
| `xvfbPssKb` | {'int': 4236} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 968} |
| `kind` | {'str': 968} |
| `source` | {'str': 968} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4236 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
