# sandbox_telemetry_parse — 2026-12-14 21:58:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1959718 lines=4319
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1913 |
| `process_role_sample` | 1913 |
| `store_fuse_start` | 485 |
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
| `chromeBrowserPssKb` | {'int': 1913} |
| `chromeGpuPssKb` | {'int': 1913} |
| `chromeOtherPssKb` | {'int': 1913} |
| `chromeProcesses` | {'int': 1913} |
| `chromeProfiles` | {'int': 1913} |
| `chromeRendererMaxPssKb` | {'int': 1913} |
| `chromeRendererPssKb` | {'int': 1913} |
| `chromeRenderers` | {'int': 1913} |
| `chromeTabs` | {'int': 1913} |
| `chromeTabsProbedProfiles` | {'int': 1913} |
| `chromeUtilityPssKb` | {'int': 1913} |
| `desktopPssKb` | {'int': 1913} |
| `hostPssKb` | {'int': 1913} |
| `kind` | {'str': 1913} |
| `memAvailableKb` | {'int': 1913} |
| `memTotalKb` | {'int': 1913} |
| `otherPssKb` | {'int': 1913} |
| `processes` | {'int': 1913} |
| `pssFallbackProcesses` | {'int': 1913} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1913} |
| `boundedLogPssKb` | {'int': 1913} |
| `boxNodeOtherPssKb` | {'int': 1913} |
| `cookiePersistPssKb` | {'int': 1913} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1913} |
| `execDaemonWindowProcesses` | {'int': 1913} |
| `execDaemonWindowPssKb` | {'int': 1913} |
| `kind` | {'str': 1913} |
| `playwrightServerPssKb` | {'int': 1913} |
| `playwrightWorkerPssKb` | {'int': 1913} |
| `sandHostPssKb` | {'int': 1913} |
| `sessionSyncPssKb` | {'int': 1913} |
| `supervisorPssKb` | {'int': 1913} |
| `uaGovernorPssKb` | {'int': 1913} |
| `unrecognizedNodeProcesses` | {'int': 1913} |
| `unrecognizedNodePssKb` | {'int': 1913} |
| `webBotAuthPssKb` | {'int': 1913} |
| `windowRouterPssKb` | {'int': 1913} |
| `xfcePanelPssKb` | {'int': 1913} |
| `xvfbPssKb` | {'int': 1913} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 485} |
| `kind` | {'str': 485} |
| `source` | {'str': 485} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1913 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
