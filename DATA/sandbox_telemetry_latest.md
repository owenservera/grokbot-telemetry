# sandbox_telemetry_parse — 2026-12-18 11:31:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5762265 lines=12494
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5620 |
| `process_role_sample` | 5620 |
| `store_fuse_start` | 1244 |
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
| `chromeBrowserPssKb` | {'int': 5620} |
| `chromeGpuPssKb` | {'int': 5620} |
| `chromeOtherPssKb` | {'int': 5620} |
| `chromeProcesses` | {'int': 5620} |
| `chromeProfiles` | {'int': 5620} |
| `chromeRendererMaxPssKb` | {'int': 5620} |
| `chromeRendererPssKb` | {'int': 5620} |
| `chromeRenderers` | {'int': 5620} |
| `chromeTabs` | {'int': 5620} |
| `chromeTabsProbedProfiles` | {'int': 5620} |
| `chromeUtilityPssKb` | {'int': 5620} |
| `desktopPssKb` | {'int': 5620} |
| `hostPssKb` | {'int': 5620} |
| `kind` | {'str': 5620} |
| `memAvailableKb` | {'int': 5620} |
| `memTotalKb` | {'int': 5620} |
| `otherPssKb` | {'int': 5620} |
| `processes` | {'int': 5620} |
| `pssFallbackProcesses` | {'int': 5620} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5620} |
| `boundedLogPssKb` | {'int': 5620} |
| `boxNodeOtherPssKb` | {'int': 5620} |
| `cookiePersistPssKb` | {'int': 5620} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5620} |
| `execDaemonWindowProcesses` | {'int': 5620} |
| `execDaemonWindowPssKb` | {'int': 5620} |
| `kind` | {'str': 5620} |
| `playwrightServerPssKb` | {'int': 5620} |
| `playwrightWorkerPssKb` | {'int': 5620} |
| `sandHostPssKb` | {'int': 5620} |
| `sessionSyncPssKb` | {'int': 5620} |
| `supervisorPssKb` | {'int': 5620} |
| `uaGovernorPssKb` | {'int': 5620} |
| `unrecognizedNodeProcesses` | {'int': 5620} |
| `unrecognizedNodePssKb` | {'int': 5620} |
| `webBotAuthPssKb` | {'int': 5620} |
| `windowRouterPssKb` | {'int': 5620} |
| `xfcePanelPssKb` | {'int': 5620} |
| `xvfbPssKb` | {'int': 5620} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1244} |
| `kind` | {'str': 1244} |
| `source` | {'str': 1244} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5620 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
