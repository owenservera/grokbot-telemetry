# sandbox_telemetry_parse — 2026-12-17 04:35:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4365268 lines=9497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4256 |
| `process_role_sample` | 4256 |
| `store_fuse_start` | 975 |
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
| `chromeBrowserPssKb` | {'int': 4256} |
| `chromeGpuPssKb` | {'int': 4256} |
| `chromeOtherPssKb` | {'int': 4256} |
| `chromeProcesses` | {'int': 4256} |
| `chromeProfiles` | {'int': 4256} |
| `chromeRendererMaxPssKb` | {'int': 4256} |
| `chromeRendererPssKb` | {'int': 4256} |
| `chromeRenderers` | {'int': 4256} |
| `chromeTabs` | {'int': 4256} |
| `chromeTabsProbedProfiles` | {'int': 4256} |
| `chromeUtilityPssKb` | {'int': 4256} |
| `desktopPssKb` | {'int': 4256} |
| `hostPssKb` | {'int': 4256} |
| `kind` | {'str': 4256} |
| `memAvailableKb` | {'int': 4256} |
| `memTotalKb` | {'int': 4256} |
| `otherPssKb` | {'int': 4256} |
| `processes` | {'int': 4256} |
| `pssFallbackProcesses` | {'int': 4256} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4256} |
| `boundedLogPssKb` | {'int': 4256} |
| `boxNodeOtherPssKb` | {'int': 4256} |
| `cookiePersistPssKb` | {'int': 4256} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4256} |
| `execDaemonWindowProcesses` | {'int': 4256} |
| `execDaemonWindowPssKb` | {'int': 4256} |
| `kind` | {'str': 4256} |
| `playwrightServerPssKb` | {'int': 4256} |
| `playwrightWorkerPssKb` | {'int': 4256} |
| `sandHostPssKb` | {'int': 4256} |
| `sessionSyncPssKb` | {'int': 4256} |
| `supervisorPssKb` | {'int': 4256} |
| `uaGovernorPssKb` | {'int': 4256} |
| `unrecognizedNodeProcesses` | {'int': 4256} |
| `unrecognizedNodePssKb` | {'int': 4256} |
| `webBotAuthPssKb` | {'int': 4256} |
| `windowRouterPssKb` | {'int': 4256} |
| `xfcePanelPssKb` | {'int': 4256} |
| `xvfbPssKb` | {'int': 4256} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 975} |
| `kind` | {'str': 975} |
| `source` | {'str': 975} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4256 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
