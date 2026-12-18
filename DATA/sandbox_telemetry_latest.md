# sandbox_telemetry_parse — 2026-12-18 05:17:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5484685 lines=11898
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5348 |
| `process_role_sample` | 5348 |
| `store_fuse_start` | 1192 |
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
| `chromeBrowserPssKb` | {'int': 5348} |
| `chromeGpuPssKb` | {'int': 5348} |
| `chromeOtherPssKb` | {'int': 5348} |
| `chromeProcesses` | {'int': 5348} |
| `chromeProfiles` | {'int': 5348} |
| `chromeRendererMaxPssKb` | {'int': 5348} |
| `chromeRendererPssKb` | {'int': 5348} |
| `chromeRenderers` | {'int': 5348} |
| `chromeTabs` | {'int': 5348} |
| `chromeTabsProbedProfiles` | {'int': 5348} |
| `chromeUtilityPssKb` | {'int': 5348} |
| `desktopPssKb` | {'int': 5348} |
| `hostPssKb` | {'int': 5348} |
| `kind` | {'str': 5348} |
| `memAvailableKb` | {'int': 5348} |
| `memTotalKb` | {'int': 5348} |
| `otherPssKb` | {'int': 5348} |
| `processes` | {'int': 5348} |
| `pssFallbackProcesses` | {'int': 5348} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5348} |
| `boundedLogPssKb` | {'int': 5348} |
| `boxNodeOtherPssKb` | {'int': 5348} |
| `cookiePersistPssKb` | {'int': 5348} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5348} |
| `execDaemonWindowProcesses` | {'int': 5348} |
| `execDaemonWindowPssKb` | {'int': 5348} |
| `kind` | {'str': 5348} |
| `playwrightServerPssKb` | {'int': 5348} |
| `playwrightWorkerPssKb` | {'int': 5348} |
| `sandHostPssKb` | {'int': 5348} |
| `sessionSyncPssKb` | {'int': 5348} |
| `supervisorPssKb` | {'int': 5348} |
| `uaGovernorPssKb` | {'int': 5348} |
| `unrecognizedNodeProcesses` | {'int': 5348} |
| `unrecognizedNodePssKb` | {'int': 5348} |
| `webBotAuthPssKb` | {'int': 5348} |
| `windowRouterPssKb` | {'int': 5348} |
| `xfcePanelPssKb` | {'int': 5348} |
| `xvfbPssKb` | {'int': 5348} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1192} |
| `kind` | {'str': 1192} |
| `source` | {'str': 1192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5348 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
