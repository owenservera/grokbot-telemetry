# sandbox_telemetry_parse — 2026-12-18 19:11:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6067078 lines=13168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5917 |
| `process_role_sample` | 5917 |
| `store_fuse_start` | 1324 |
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
| `chromeBrowserPssKb` | {'int': 5917} |
| `chromeGpuPssKb` | {'int': 5917} |
| `chromeOtherPssKb` | {'int': 5917} |
| `chromeProcesses` | {'int': 5917} |
| `chromeProfiles` | {'int': 5917} |
| `chromeRendererMaxPssKb` | {'int': 5917} |
| `chromeRendererPssKb` | {'int': 5917} |
| `chromeRenderers` | {'int': 5917} |
| `chromeTabs` | {'int': 5917} |
| `chromeTabsProbedProfiles` | {'int': 5917} |
| `chromeUtilityPssKb` | {'int': 5917} |
| `desktopPssKb` | {'int': 5917} |
| `hostPssKb` | {'int': 5917} |
| `kind` | {'str': 5917} |
| `memAvailableKb` | {'int': 5917} |
| `memTotalKb` | {'int': 5917} |
| `otherPssKb` | {'int': 5917} |
| `processes` | {'int': 5917} |
| `pssFallbackProcesses` | {'int': 5917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5917} |
| `boundedLogPssKb` | {'int': 5917} |
| `boxNodeOtherPssKb` | {'int': 5917} |
| `cookiePersistPssKb` | {'int': 5917} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5917} |
| `execDaemonWindowProcesses` | {'int': 5917} |
| `execDaemonWindowPssKb` | {'int': 5917} |
| `kind` | {'str': 5917} |
| `playwrightServerPssKb` | {'int': 5917} |
| `playwrightWorkerPssKb` | {'int': 5917} |
| `sandHostPssKb` | {'int': 5917} |
| `sessionSyncPssKb` | {'int': 5917} |
| `supervisorPssKb` | {'int': 5917} |
| `uaGovernorPssKb` | {'int': 5917} |
| `unrecognizedNodeProcesses` | {'int': 5917} |
| `unrecognizedNodePssKb` | {'int': 5917} |
| `webBotAuthPssKb` | {'int': 5917} |
| `windowRouterPssKb` | {'int': 5917} |
| `xfcePanelPssKb` | {'int': 5917} |
| `xvfbPssKb` | {'int': 5917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1324} |
| `kind` | {'str': 1324} |
| `source` | {'str': 1324} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
