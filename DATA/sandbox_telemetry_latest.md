# sandbox_telemetry_parse — 2026-12-17 03:14:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4302615 lines=9362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4195 |
| `process_role_sample` | 4195 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4195} |
| `chromeGpuPssKb` | {'int': 4195} |
| `chromeOtherPssKb` | {'int': 4195} |
| `chromeProcesses` | {'int': 4195} |
| `chromeProfiles` | {'int': 4195} |
| `chromeRendererMaxPssKb` | {'int': 4195} |
| `chromeRendererPssKb` | {'int': 4195} |
| `chromeRenderers` | {'int': 4195} |
| `chromeTabs` | {'int': 4195} |
| `chromeTabsProbedProfiles` | {'int': 4195} |
| `chromeUtilityPssKb` | {'int': 4195} |
| `desktopPssKb` | {'int': 4195} |
| `hostPssKb` | {'int': 4195} |
| `kind` | {'str': 4195} |
| `memAvailableKb` | {'int': 4195} |
| `memTotalKb` | {'int': 4195} |
| `otherPssKb` | {'int': 4195} |
| `processes` | {'int': 4195} |
| `pssFallbackProcesses` | {'int': 4195} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4195} |
| `boundedLogPssKb` | {'int': 4195} |
| `boxNodeOtherPssKb` | {'int': 4195} |
| `cookiePersistPssKb` | {'int': 4195} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4195} |
| `execDaemonWindowProcesses` | {'int': 4195} |
| `execDaemonWindowPssKb` | {'int': 4195} |
| `kind` | {'str': 4195} |
| `playwrightServerPssKb` | {'int': 4195} |
| `playwrightWorkerPssKb` | {'int': 4195} |
| `sandHostPssKb` | {'int': 4195} |
| `sessionSyncPssKb` | {'int': 4195} |
| `supervisorPssKb` | {'int': 4195} |
| `uaGovernorPssKb` | {'int': 4195} |
| `unrecognizedNodeProcesses` | {'int': 4195} |
| `unrecognizedNodePssKb` | {'int': 4195} |
| `webBotAuthPssKb` | {'int': 4195} |
| `windowRouterPssKb` | {'int': 4195} |
| `xfcePanelPssKb` | {'int': 4195} |
| `xvfbPssKb` | {'int': 4195} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4195 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
