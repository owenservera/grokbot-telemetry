# sandbox_telemetry_parse — 2026-12-22 21:41:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7928067 lines=17200
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7734 |
| `process_role_sample` | 7734 |
| `store_fuse_start` | 1720 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7734} |
| `chromeGpuPssKb` | {'int': 7734} |
| `chromeOtherPssKb` | {'int': 7734} |
| `chromeProcesses` | {'int': 7734} |
| `chromeProfiles` | {'int': 7734} |
| `chromeRendererMaxPssKb` | {'int': 7734} |
| `chromeRendererPssKb` | {'int': 7734} |
| `chromeRenderers` | {'int': 7734} |
| `chromeTabs` | {'int': 7734} |
| `chromeTabsProbedProfiles` | {'int': 7734} |
| `chromeUtilityPssKb` | {'int': 7734} |
| `desktopPssKb` | {'int': 7734} |
| `hostPssKb` | {'int': 7734} |
| `kind` | {'str': 7734} |
| `memAvailableKb` | {'int': 7734} |
| `memTotalKb` | {'int': 7734} |
| `otherPssKb` | {'int': 7734} |
| `processes` | {'int': 7734} |
| `pssFallbackProcesses` | {'int': 7734} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7734} |
| `boundedLogPssKb` | {'int': 7734} |
| `boxNodeOtherPssKb` | {'int': 7734} |
| `cookiePersistPssKb` | {'int': 7734} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7734} |
| `execDaemonWindowProcesses` | {'int': 7734} |
| `execDaemonWindowPssKb` | {'int': 7734} |
| `kind` | {'str': 7734} |
| `playwrightServerPssKb` | {'int': 7734} |
| `playwrightWorkerPssKb` | {'int': 7734} |
| `sandHostPssKb` | {'int': 7734} |
| `sessionSyncPssKb` | {'int': 7734} |
| `supervisorPssKb` | {'int': 7734} |
| `uaGovernorPssKb` | {'int': 7734} |
| `unrecognizedNodeProcesses` | {'int': 7734} |
| `unrecognizedNodePssKb` | {'int': 7734} |
| `webBotAuthPssKb` | {'int': 7734} |
| `windowRouterPssKb` | {'int': 7734} |
| `xfcePanelPssKb` | {'int': 7734} |
| `xvfbPssKb` | {'int': 7734} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1720} |
| `kind` | {'str': 1720} |
| `source` | {'str': 1720} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7734 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
