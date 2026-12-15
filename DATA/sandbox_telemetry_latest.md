# sandbox_telemetry_parse — 2026-12-15 06:33:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2335251 lines=5128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2279 |
| `process_role_sample` | 2279 |
| `store_fuse_start` | 562 |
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
| `chromeBrowserPssKb` | {'int': 2279} |
| `chromeGpuPssKb` | {'int': 2279} |
| `chromeOtherPssKb` | {'int': 2279} |
| `chromeProcesses` | {'int': 2279} |
| `chromeProfiles` | {'int': 2279} |
| `chromeRendererMaxPssKb` | {'int': 2279} |
| `chromeRendererPssKb` | {'int': 2279} |
| `chromeRenderers` | {'int': 2279} |
| `chromeTabs` | {'int': 2279} |
| `chromeTabsProbedProfiles` | {'int': 2279} |
| `chromeUtilityPssKb` | {'int': 2279} |
| `desktopPssKb` | {'int': 2279} |
| `hostPssKb` | {'int': 2279} |
| `kind` | {'str': 2279} |
| `memAvailableKb` | {'int': 2279} |
| `memTotalKb` | {'int': 2279} |
| `otherPssKb` | {'int': 2279} |
| `processes` | {'int': 2279} |
| `pssFallbackProcesses` | {'int': 2279} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2279} |
| `boundedLogPssKb` | {'int': 2279} |
| `boxNodeOtherPssKb` | {'int': 2279} |
| `cookiePersistPssKb` | {'int': 2279} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2279} |
| `execDaemonWindowProcesses` | {'int': 2279} |
| `execDaemonWindowPssKb` | {'int': 2279} |
| `kind` | {'str': 2279} |
| `playwrightServerPssKb` | {'int': 2279} |
| `playwrightWorkerPssKb` | {'int': 2279} |
| `sandHostPssKb` | {'int': 2279} |
| `sessionSyncPssKb` | {'int': 2279} |
| `supervisorPssKb` | {'int': 2279} |
| `uaGovernorPssKb` | {'int': 2279} |
| `unrecognizedNodeProcesses` | {'int': 2279} |
| `unrecognizedNodePssKb` | {'int': 2279} |
| `webBotAuthPssKb` | {'int': 2279} |
| `windowRouterPssKb` | {'int': 2279} |
| `xfcePanelPssKb` | {'int': 2279} |
| `xvfbPssKb` | {'int': 2279} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 562} |
| `kind` | {'str': 562} |
| `source` | {'str': 562} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2279 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
