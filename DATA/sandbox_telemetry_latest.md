# sandbox_telemetry_parse — 2026-12-21 21:09:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6919966 lines=15005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6752 |
| `process_role_sample` | 6752 |
| `store_fuse_start` | 1489 |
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
| `chromeBrowserPssKb` | {'int': 6752} |
| `chromeGpuPssKb` | {'int': 6752} |
| `chromeOtherPssKb` | {'int': 6752} |
| `chromeProcesses` | {'int': 6752} |
| `chromeProfiles` | {'int': 6752} |
| `chromeRendererMaxPssKb` | {'int': 6752} |
| `chromeRendererPssKb` | {'int': 6752} |
| `chromeRenderers` | {'int': 6752} |
| `chromeTabs` | {'int': 6752} |
| `chromeTabsProbedProfiles` | {'int': 6752} |
| `chromeUtilityPssKb` | {'int': 6752} |
| `desktopPssKb` | {'int': 6752} |
| `hostPssKb` | {'int': 6752} |
| `kind` | {'str': 6752} |
| `memAvailableKb` | {'int': 6752} |
| `memTotalKb` | {'int': 6752} |
| `otherPssKb` | {'int': 6752} |
| `processes` | {'int': 6752} |
| `pssFallbackProcesses` | {'int': 6752} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6752} |
| `boundedLogPssKb` | {'int': 6752} |
| `boxNodeOtherPssKb` | {'int': 6752} |
| `cookiePersistPssKb` | {'int': 6752} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6752} |
| `execDaemonWindowProcesses` | {'int': 6752} |
| `execDaemonWindowPssKb` | {'int': 6752} |
| `kind` | {'str': 6752} |
| `playwrightServerPssKb` | {'int': 6752} |
| `playwrightWorkerPssKb` | {'int': 6752} |
| `sandHostPssKb` | {'int': 6752} |
| `sessionSyncPssKb` | {'int': 6752} |
| `supervisorPssKb` | {'int': 6752} |
| `uaGovernorPssKb` | {'int': 6752} |
| `unrecognizedNodeProcesses` | {'int': 6752} |
| `unrecognizedNodePssKb` | {'int': 6752} |
| `webBotAuthPssKb` | {'int': 6752} |
| `windowRouterPssKb` | {'int': 6752} |
| `xfcePanelPssKb` | {'int': 6752} |
| `xvfbPssKb` | {'int': 6752} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1489} |
| `kind` | {'str': 1489} |
| `source` | {'str': 1489} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6752 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
