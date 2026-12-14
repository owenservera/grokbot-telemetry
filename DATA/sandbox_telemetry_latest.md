# sandbox_telemetry_parse — 2026-12-14 14:38:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1650353 lines=3648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1612 |
| `process_role_sample` | 1612 |
| `store_fuse_start` | 416 |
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
| `chromeBrowserPssKb` | {'int': 1612} |
| `chromeGpuPssKb` | {'int': 1612} |
| `chromeOtherPssKb` | {'int': 1612} |
| `chromeProcesses` | {'int': 1612} |
| `chromeProfiles` | {'int': 1612} |
| `chromeRendererMaxPssKb` | {'int': 1612} |
| `chromeRendererPssKb` | {'int': 1612} |
| `chromeRenderers` | {'int': 1612} |
| `chromeTabs` | {'int': 1612} |
| `chromeTabsProbedProfiles` | {'int': 1612} |
| `chromeUtilityPssKb` | {'int': 1612} |
| `desktopPssKb` | {'int': 1612} |
| `hostPssKb` | {'int': 1612} |
| `kind` | {'str': 1612} |
| `memAvailableKb` | {'int': 1612} |
| `memTotalKb` | {'int': 1612} |
| `otherPssKb` | {'int': 1612} |
| `processes` | {'int': 1612} |
| `pssFallbackProcesses` | {'int': 1612} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1612} |
| `boundedLogPssKb` | {'int': 1612} |
| `boxNodeOtherPssKb` | {'int': 1612} |
| `cookiePersistPssKb` | {'int': 1612} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1612} |
| `execDaemonWindowProcesses` | {'int': 1612} |
| `execDaemonWindowPssKb` | {'int': 1612} |
| `kind` | {'str': 1612} |
| `playwrightServerPssKb` | {'int': 1612} |
| `playwrightWorkerPssKb` | {'int': 1612} |
| `sandHostPssKb` | {'int': 1612} |
| `sessionSyncPssKb` | {'int': 1612} |
| `supervisorPssKb` | {'int': 1612} |
| `uaGovernorPssKb` | {'int': 1612} |
| `unrecognizedNodeProcesses` | {'int': 1612} |
| `unrecognizedNodePssKb` | {'int': 1612} |
| `webBotAuthPssKb` | {'int': 1612} |
| `windowRouterPssKb` | {'int': 1612} |
| `xfcePanelPssKb` | {'int': 1612} |
| `xvfbPssKb` | {'int': 1612} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 416} |
| `kind` | {'str': 416} |
| `source` | {'str': 416} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1612 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
