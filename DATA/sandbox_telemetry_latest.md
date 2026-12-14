# sandbox_telemetry_parse — 2026-12-14 17:28:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1778533 lines=3922
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1737 |
| `process_role_sample` | 1737 |
| `store_fuse_start` | 440 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1737} |
| `chromeGpuPssKb` | {'int': 1737} |
| `chromeOtherPssKb` | {'int': 1737} |
| `chromeProcesses` | {'int': 1737} |
| `chromeProfiles` | {'int': 1737} |
| `chromeRendererMaxPssKb` | {'int': 1737} |
| `chromeRendererPssKb` | {'int': 1737} |
| `chromeRenderers` | {'int': 1737} |
| `chromeTabs` | {'int': 1737} |
| `chromeTabsProbedProfiles` | {'int': 1737} |
| `chromeUtilityPssKb` | {'int': 1737} |
| `desktopPssKb` | {'int': 1737} |
| `hostPssKb` | {'int': 1737} |
| `kind` | {'str': 1737} |
| `memAvailableKb` | {'int': 1737} |
| `memTotalKb` | {'int': 1737} |
| `otherPssKb` | {'int': 1737} |
| `processes` | {'int': 1737} |
| `pssFallbackProcesses` | {'int': 1737} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1737} |
| `boundedLogPssKb` | {'int': 1737} |
| `boxNodeOtherPssKb` | {'int': 1737} |
| `cookiePersistPssKb` | {'int': 1737} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1737} |
| `execDaemonWindowProcesses` | {'int': 1737} |
| `execDaemonWindowPssKb` | {'int': 1737} |
| `kind` | {'str': 1737} |
| `playwrightServerPssKb` | {'int': 1737} |
| `playwrightWorkerPssKb` | {'int': 1737} |
| `sandHostPssKb` | {'int': 1737} |
| `sessionSyncPssKb` | {'int': 1737} |
| `supervisorPssKb` | {'int': 1737} |
| `uaGovernorPssKb` | {'int': 1737} |
| `unrecognizedNodeProcesses` | {'int': 1737} |
| `unrecognizedNodePssKb` | {'int': 1737} |
| `webBotAuthPssKb` | {'int': 1737} |
| `windowRouterPssKb` | {'int': 1737} |
| `xfcePanelPssKb` | {'int': 1737} |
| `xvfbPssKb` | {'int': 1737} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 440} |
| `kind` | {'str': 440} |
| `source` | {'str': 440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1737 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
