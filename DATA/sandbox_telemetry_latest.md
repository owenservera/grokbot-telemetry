# sandbox_telemetry_parse — 2026-12-17 10:18:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4631848 lines=10066
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4516 |
| `process_role_sample` | 4516 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4516} |
| `chromeGpuPssKb` | {'int': 4516} |
| `chromeOtherPssKb` | {'int': 4516} |
| `chromeProcesses` | {'int': 4516} |
| `chromeProfiles` | {'int': 4516} |
| `chromeRendererMaxPssKb` | {'int': 4516} |
| `chromeRendererPssKb` | {'int': 4516} |
| `chromeRenderers` | {'int': 4516} |
| `chromeTabs` | {'int': 4516} |
| `chromeTabsProbedProfiles` | {'int': 4516} |
| `chromeUtilityPssKb` | {'int': 4516} |
| `desktopPssKb` | {'int': 4516} |
| `hostPssKb` | {'int': 4516} |
| `kind` | {'str': 4516} |
| `memAvailableKb` | {'int': 4516} |
| `memTotalKb` | {'int': 4516} |
| `otherPssKb` | {'int': 4516} |
| `processes` | {'int': 4516} |
| `pssFallbackProcesses` | {'int': 4516} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4516} |
| `boundedLogPssKb` | {'int': 4516} |
| `boxNodeOtherPssKb` | {'int': 4516} |
| `cookiePersistPssKb` | {'int': 4516} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4516} |
| `execDaemonWindowProcesses` | {'int': 4516} |
| `execDaemonWindowPssKb` | {'int': 4516} |
| `kind` | {'str': 4516} |
| `playwrightServerPssKb` | {'int': 4516} |
| `playwrightWorkerPssKb` | {'int': 4516} |
| `sandHostPssKb` | {'int': 4516} |
| `sessionSyncPssKb` | {'int': 4516} |
| `supervisorPssKb` | {'int': 4516} |
| `uaGovernorPssKb` | {'int': 4516} |
| `unrecognizedNodeProcesses` | {'int': 4516} |
| `unrecognizedNodePssKb` | {'int': 4516} |
| `webBotAuthPssKb` | {'int': 4516} |
| `windowRouterPssKb` | {'int': 4516} |
| `xfcePanelPssKb` | {'int': 4516} |
| `xvfbPssKb` | {'int': 4516} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4516 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
