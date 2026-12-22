# sandbox_telemetry_parse — 2026-12-22 01:45:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7116213 lines=15431
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6944 |
| `process_role_sample` | 6944 |
| `store_fuse_start` | 1531 |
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
| `chromeBrowserPssKb` | {'int': 6944} |
| `chromeGpuPssKb` | {'int': 6944} |
| `chromeOtherPssKb` | {'int': 6944} |
| `chromeProcesses` | {'int': 6944} |
| `chromeProfiles` | {'int': 6944} |
| `chromeRendererMaxPssKb` | {'int': 6944} |
| `chromeRendererPssKb` | {'int': 6944} |
| `chromeRenderers` | {'int': 6944} |
| `chromeTabs` | {'int': 6944} |
| `chromeTabsProbedProfiles` | {'int': 6944} |
| `chromeUtilityPssKb` | {'int': 6944} |
| `desktopPssKb` | {'int': 6944} |
| `hostPssKb` | {'int': 6944} |
| `kind` | {'str': 6944} |
| `memAvailableKb` | {'int': 6944} |
| `memTotalKb` | {'int': 6944} |
| `otherPssKb` | {'int': 6944} |
| `processes` | {'int': 6944} |
| `pssFallbackProcesses` | {'int': 6944} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6944} |
| `boundedLogPssKb` | {'int': 6944} |
| `boxNodeOtherPssKb` | {'int': 6944} |
| `cookiePersistPssKb` | {'int': 6944} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6944} |
| `execDaemonWindowProcesses` | {'int': 6944} |
| `execDaemonWindowPssKb` | {'int': 6944} |
| `kind` | {'str': 6944} |
| `playwrightServerPssKb` | {'int': 6944} |
| `playwrightWorkerPssKb` | {'int': 6944} |
| `sandHostPssKb` | {'int': 6944} |
| `sessionSyncPssKb` | {'int': 6944} |
| `supervisorPssKb` | {'int': 6944} |
| `uaGovernorPssKb` | {'int': 6944} |
| `unrecognizedNodeProcesses` | {'int': 6944} |
| `unrecognizedNodePssKb` | {'int': 6944} |
| `webBotAuthPssKb` | {'int': 6944} |
| `windowRouterPssKb` | {'int': 6944} |
| `xfcePanelPssKb` | {'int': 6944} |
| `xvfbPssKb` | {'int': 6944} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1531} |
| `kind` | {'str': 1531} |
| `source` | {'str': 1531} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6944 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
