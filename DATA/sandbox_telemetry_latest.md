# sandbox_telemetry_parse — 2026-12-16 01:47:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3168986 lines=6937
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3090 |
| `process_role_sample` | 3090 |
| `store_fuse_start` | 747 |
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
| `chromeBrowserPssKb` | {'int': 3090} |
| `chromeGpuPssKb` | {'int': 3090} |
| `chromeOtherPssKb` | {'int': 3090} |
| `chromeProcesses` | {'int': 3090} |
| `chromeProfiles` | {'int': 3090} |
| `chromeRendererMaxPssKb` | {'int': 3090} |
| `chromeRendererPssKb` | {'int': 3090} |
| `chromeRenderers` | {'int': 3090} |
| `chromeTabs` | {'int': 3090} |
| `chromeTabsProbedProfiles` | {'int': 3090} |
| `chromeUtilityPssKb` | {'int': 3090} |
| `desktopPssKb` | {'int': 3090} |
| `hostPssKb` | {'int': 3090} |
| `kind` | {'str': 3090} |
| `memAvailableKb` | {'int': 3090} |
| `memTotalKb` | {'int': 3090} |
| `otherPssKb` | {'int': 3090} |
| `processes` | {'int': 3090} |
| `pssFallbackProcesses` | {'int': 3090} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3090} |
| `boundedLogPssKb` | {'int': 3090} |
| `boxNodeOtherPssKb` | {'int': 3090} |
| `cookiePersistPssKb` | {'int': 3090} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3090} |
| `execDaemonWindowProcesses` | {'int': 3090} |
| `execDaemonWindowPssKb` | {'int': 3090} |
| `kind` | {'str': 3090} |
| `playwrightServerPssKb` | {'int': 3090} |
| `playwrightWorkerPssKb` | {'int': 3090} |
| `sandHostPssKb` | {'int': 3090} |
| `sessionSyncPssKb` | {'int': 3090} |
| `supervisorPssKb` | {'int': 3090} |
| `uaGovernorPssKb` | {'int': 3090} |
| `unrecognizedNodeProcesses` | {'int': 3090} |
| `unrecognizedNodePssKb` | {'int': 3090} |
| `webBotAuthPssKb` | {'int': 3090} |
| `windowRouterPssKb` | {'int': 3090} |
| `xfcePanelPssKb` | {'int': 3090} |
| `xvfbPssKb` | {'int': 3090} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 747} |
| `kind` | {'str': 747} |
| `source` | {'str': 747} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3090 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
