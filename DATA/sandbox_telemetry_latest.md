# sandbox_telemetry_parse — 2026-12-17 17:42:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4975539 lines=10802
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4851 |
| `process_role_sample` | 4851 |
| `store_fuse_start` | 1090 |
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
| `chromeBrowserPssKb` | {'int': 4851} |
| `chromeGpuPssKb` | {'int': 4851} |
| `chromeOtherPssKb` | {'int': 4851} |
| `chromeProcesses` | {'int': 4851} |
| `chromeProfiles` | {'int': 4851} |
| `chromeRendererMaxPssKb` | {'int': 4851} |
| `chromeRendererPssKb` | {'int': 4851} |
| `chromeRenderers` | {'int': 4851} |
| `chromeTabs` | {'int': 4851} |
| `chromeTabsProbedProfiles` | {'int': 4851} |
| `chromeUtilityPssKb` | {'int': 4851} |
| `desktopPssKb` | {'int': 4851} |
| `hostPssKb` | {'int': 4851} |
| `kind` | {'str': 4851} |
| `memAvailableKb` | {'int': 4851} |
| `memTotalKb` | {'int': 4851} |
| `otherPssKb` | {'int': 4851} |
| `processes` | {'int': 4851} |
| `pssFallbackProcesses` | {'int': 4851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4851} |
| `boundedLogPssKb` | {'int': 4851} |
| `boxNodeOtherPssKb` | {'int': 4851} |
| `cookiePersistPssKb` | {'int': 4851} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4851} |
| `execDaemonWindowProcesses` | {'int': 4851} |
| `execDaemonWindowPssKb` | {'int': 4851} |
| `kind` | {'str': 4851} |
| `playwrightServerPssKb` | {'int': 4851} |
| `playwrightWorkerPssKb` | {'int': 4851} |
| `sandHostPssKb` | {'int': 4851} |
| `sessionSyncPssKb` | {'int': 4851} |
| `supervisorPssKb` | {'int': 4851} |
| `uaGovernorPssKb` | {'int': 4851} |
| `unrecognizedNodeProcesses` | {'int': 4851} |
| `unrecognizedNodePssKb` | {'int': 4851} |
| `webBotAuthPssKb` | {'int': 4851} |
| `windowRouterPssKb` | {'int': 4851} |
| `xfcePanelPssKb` | {'int': 4851} |
| `xvfbPssKb` | {'int': 4851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1090} |
| `kind` | {'str': 1090} |
| `source` | {'str': 1090} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
