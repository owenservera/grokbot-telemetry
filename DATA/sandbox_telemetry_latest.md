# sandbox_telemetry_parse — 2026-12-16 09:42:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3504178 lines=7662
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3416 |
| `process_role_sample` | 3416 |
| `store_fuse_start` | 820 |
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
| `chromeBrowserPssKb` | {'int': 3416} |
| `chromeGpuPssKb` | {'int': 3416} |
| `chromeOtherPssKb` | {'int': 3416} |
| `chromeProcesses` | {'int': 3416} |
| `chromeProfiles` | {'int': 3416} |
| `chromeRendererMaxPssKb` | {'int': 3416} |
| `chromeRendererPssKb` | {'int': 3416} |
| `chromeRenderers` | {'int': 3416} |
| `chromeTabs` | {'int': 3416} |
| `chromeTabsProbedProfiles` | {'int': 3416} |
| `chromeUtilityPssKb` | {'int': 3416} |
| `desktopPssKb` | {'int': 3416} |
| `hostPssKb` | {'int': 3416} |
| `kind` | {'str': 3416} |
| `memAvailableKb` | {'int': 3416} |
| `memTotalKb` | {'int': 3416} |
| `otherPssKb` | {'int': 3416} |
| `processes` | {'int': 3416} |
| `pssFallbackProcesses` | {'int': 3416} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3416} |
| `boundedLogPssKb` | {'int': 3416} |
| `boxNodeOtherPssKb` | {'int': 3416} |
| `cookiePersistPssKb` | {'int': 3416} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3416} |
| `execDaemonWindowProcesses` | {'int': 3416} |
| `execDaemonWindowPssKb` | {'int': 3416} |
| `kind` | {'str': 3416} |
| `playwrightServerPssKb` | {'int': 3416} |
| `playwrightWorkerPssKb` | {'int': 3416} |
| `sandHostPssKb` | {'int': 3416} |
| `sessionSyncPssKb` | {'int': 3416} |
| `supervisorPssKb` | {'int': 3416} |
| `uaGovernorPssKb` | {'int': 3416} |
| `unrecognizedNodeProcesses` | {'int': 3416} |
| `unrecognizedNodePssKb` | {'int': 3416} |
| `webBotAuthPssKb` | {'int': 3416} |
| `windowRouterPssKb` | {'int': 3416} |
| `xfcePanelPssKb` | {'int': 3416} |
| `xvfbPssKb` | {'int': 3416} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 820} |
| `kind` | {'str': 820} |
| `source` | {'str': 820} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3416 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
