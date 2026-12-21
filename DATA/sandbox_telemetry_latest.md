# sandbox_telemetry_parse — 2026-12-21 22:43:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6989260 lines=15153
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6820 |
| `process_role_sample` | 6820 |
| `store_fuse_start` | 1501 |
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
| `chromeBrowserPssKb` | {'int': 6820} |
| `chromeGpuPssKb` | {'int': 6820} |
| `chromeOtherPssKb` | {'int': 6820} |
| `chromeProcesses` | {'int': 6820} |
| `chromeProfiles` | {'int': 6820} |
| `chromeRendererMaxPssKb` | {'int': 6820} |
| `chromeRendererPssKb` | {'int': 6820} |
| `chromeRenderers` | {'int': 6820} |
| `chromeTabs` | {'int': 6820} |
| `chromeTabsProbedProfiles` | {'int': 6820} |
| `chromeUtilityPssKb` | {'int': 6820} |
| `desktopPssKb` | {'int': 6820} |
| `hostPssKb` | {'int': 6820} |
| `kind` | {'str': 6820} |
| `memAvailableKb` | {'int': 6820} |
| `memTotalKb` | {'int': 6820} |
| `otherPssKb` | {'int': 6820} |
| `processes` | {'int': 6820} |
| `pssFallbackProcesses` | {'int': 6820} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6820} |
| `boundedLogPssKb` | {'int': 6820} |
| `boxNodeOtherPssKb` | {'int': 6820} |
| `cookiePersistPssKb` | {'int': 6820} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6820} |
| `execDaemonWindowProcesses` | {'int': 6820} |
| `execDaemonWindowPssKb` | {'int': 6820} |
| `kind` | {'str': 6820} |
| `playwrightServerPssKb` | {'int': 6820} |
| `playwrightWorkerPssKb` | {'int': 6820} |
| `sandHostPssKb` | {'int': 6820} |
| `sessionSyncPssKb` | {'int': 6820} |
| `supervisorPssKb` | {'int': 6820} |
| `uaGovernorPssKb` | {'int': 6820} |
| `unrecognizedNodeProcesses` | {'int': 6820} |
| `unrecognizedNodePssKb` | {'int': 6820} |
| `webBotAuthPssKb` | {'int': 6820} |
| `windowRouterPssKb` | {'int': 6820} |
| `xfcePanelPssKb` | {'int': 6820} |
| `xvfbPssKb` | {'int': 6820} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1501} |
| `kind` | {'str': 1501} |
| `source` | {'str': 1501} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6820 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
