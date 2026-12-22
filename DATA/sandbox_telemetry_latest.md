# sandbox_telemetry_parse — 2026-12-22 20:19:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7875365 lines=17083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7683 |
| `process_role_sample` | 7683 |
| `store_fuse_start` | 1705 |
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
| `chromeBrowserPssKb` | {'int': 7683} |
| `chromeGpuPssKb` | {'int': 7683} |
| `chromeOtherPssKb` | {'int': 7683} |
| `chromeProcesses` | {'int': 7683} |
| `chromeProfiles` | {'int': 7683} |
| `chromeRendererMaxPssKb` | {'int': 7683} |
| `chromeRendererPssKb` | {'int': 7683} |
| `chromeRenderers` | {'int': 7683} |
| `chromeTabs` | {'int': 7683} |
| `chromeTabsProbedProfiles` | {'int': 7683} |
| `chromeUtilityPssKb` | {'int': 7683} |
| `desktopPssKb` | {'int': 7683} |
| `hostPssKb` | {'int': 7683} |
| `kind` | {'str': 7683} |
| `memAvailableKb` | {'int': 7683} |
| `memTotalKb` | {'int': 7683} |
| `otherPssKb` | {'int': 7683} |
| `processes` | {'int': 7683} |
| `pssFallbackProcesses` | {'int': 7683} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7683} |
| `boundedLogPssKb` | {'int': 7683} |
| `boxNodeOtherPssKb` | {'int': 7683} |
| `cookiePersistPssKb` | {'int': 7683} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7683} |
| `execDaemonWindowProcesses` | {'int': 7683} |
| `execDaemonWindowPssKb` | {'int': 7683} |
| `kind` | {'str': 7683} |
| `playwrightServerPssKb` | {'int': 7683} |
| `playwrightWorkerPssKb` | {'int': 7683} |
| `sandHostPssKb` | {'int': 7683} |
| `sessionSyncPssKb` | {'int': 7683} |
| `supervisorPssKb` | {'int': 7683} |
| `uaGovernorPssKb` | {'int': 7683} |
| `unrecognizedNodeProcesses` | {'int': 7683} |
| `unrecognizedNodePssKb` | {'int': 7683} |
| `webBotAuthPssKb` | {'int': 7683} |
| `windowRouterPssKb` | {'int': 7683} |
| `xfcePanelPssKb` | {'int': 7683} |
| `xvfbPssKb` | {'int': 7683} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1705} |
| `kind` | {'str': 1705} |
| `source` | {'str': 1705} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7683 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
