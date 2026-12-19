# sandbox_telemetry_parse — 2026-12-19 01:38:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6341737 lines=13761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6186 |
| `process_role_sample` | 6186 |
| `store_fuse_start` | 1379 |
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
| `chromeBrowserPssKb` | {'int': 6186} |
| `chromeGpuPssKb` | {'int': 6186} |
| `chromeOtherPssKb` | {'int': 6186} |
| `chromeProcesses` | {'int': 6186} |
| `chromeProfiles` | {'int': 6186} |
| `chromeRendererMaxPssKb` | {'int': 6186} |
| `chromeRendererPssKb` | {'int': 6186} |
| `chromeRenderers` | {'int': 6186} |
| `chromeTabs` | {'int': 6186} |
| `chromeTabsProbedProfiles` | {'int': 6186} |
| `chromeUtilityPssKb` | {'int': 6186} |
| `desktopPssKb` | {'int': 6186} |
| `hostPssKb` | {'int': 6186} |
| `kind` | {'str': 6186} |
| `memAvailableKb` | {'int': 6186} |
| `memTotalKb` | {'int': 6186} |
| `otherPssKb` | {'int': 6186} |
| `processes` | {'int': 6186} |
| `pssFallbackProcesses` | {'int': 6186} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6186} |
| `boundedLogPssKb` | {'int': 6186} |
| `boxNodeOtherPssKb` | {'int': 6186} |
| `cookiePersistPssKb` | {'int': 6186} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6186} |
| `execDaemonWindowProcesses` | {'int': 6186} |
| `execDaemonWindowPssKb` | {'int': 6186} |
| `kind` | {'str': 6186} |
| `playwrightServerPssKb` | {'int': 6186} |
| `playwrightWorkerPssKb` | {'int': 6186} |
| `sandHostPssKb` | {'int': 6186} |
| `sessionSyncPssKb` | {'int': 6186} |
| `supervisorPssKb` | {'int': 6186} |
| `uaGovernorPssKb` | {'int': 6186} |
| `unrecognizedNodeProcesses` | {'int': 6186} |
| `unrecognizedNodePssKb` | {'int': 6186} |
| `webBotAuthPssKb` | {'int': 6186} |
| `windowRouterPssKb` | {'int': 6186} |
| `xfcePanelPssKb` | {'int': 6186} |
| `xvfbPssKb` | {'int': 6186} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1379} |
| `kind` | {'str': 1379} |
| `source` | {'str': 1379} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6186 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
