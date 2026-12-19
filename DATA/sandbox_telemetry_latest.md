# sandbox_telemetry_parse — 2026-12-19 01:20:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6325567 lines=13728
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6170 |
| `process_role_sample` | 6170 |
| `store_fuse_start` | 1378 |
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
| `chromeBrowserPssKb` | {'int': 6170} |
| `chromeGpuPssKb` | {'int': 6170} |
| `chromeOtherPssKb` | {'int': 6170} |
| `chromeProcesses` | {'int': 6170} |
| `chromeProfiles` | {'int': 6170} |
| `chromeRendererMaxPssKb` | {'int': 6170} |
| `chromeRendererPssKb` | {'int': 6170} |
| `chromeRenderers` | {'int': 6170} |
| `chromeTabs` | {'int': 6170} |
| `chromeTabsProbedProfiles` | {'int': 6170} |
| `chromeUtilityPssKb` | {'int': 6170} |
| `desktopPssKb` | {'int': 6170} |
| `hostPssKb` | {'int': 6170} |
| `kind` | {'str': 6170} |
| `memAvailableKb` | {'int': 6170} |
| `memTotalKb` | {'int': 6170} |
| `otherPssKb` | {'int': 6170} |
| `processes` | {'int': 6170} |
| `pssFallbackProcesses` | {'int': 6170} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6170} |
| `boundedLogPssKb` | {'int': 6170} |
| `boxNodeOtherPssKb` | {'int': 6170} |
| `cookiePersistPssKb` | {'int': 6170} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6170} |
| `execDaemonWindowProcesses` | {'int': 6170} |
| `execDaemonWindowPssKb` | {'int': 6170} |
| `kind` | {'str': 6170} |
| `playwrightServerPssKb` | {'int': 6170} |
| `playwrightWorkerPssKb` | {'int': 6170} |
| `sandHostPssKb` | {'int': 6170} |
| `sessionSyncPssKb` | {'int': 6170} |
| `supervisorPssKb` | {'int': 6170} |
| `uaGovernorPssKb` | {'int': 6170} |
| `unrecognizedNodeProcesses` | {'int': 6170} |
| `unrecognizedNodePssKb` | {'int': 6170} |
| `webBotAuthPssKb` | {'int': 6170} |
| `windowRouterPssKb` | {'int': 6170} |
| `xfcePanelPssKb` | {'int': 6170} |
| `xvfbPssKb` | {'int': 6170} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1378} |
| `kind` | {'str': 1378} |
| `source` | {'str': 1378} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6170 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
