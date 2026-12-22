# sandbox_telemetry_parse — 2026-12-22 04:13:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7220512 lines=15658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7046 |
| `process_role_sample` | 7046 |
| `store_fuse_start` | 1554 |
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
| `chromeBrowserPssKb` | {'int': 7046} |
| `chromeGpuPssKb` | {'int': 7046} |
| `chromeOtherPssKb` | {'int': 7046} |
| `chromeProcesses` | {'int': 7046} |
| `chromeProfiles` | {'int': 7046} |
| `chromeRendererMaxPssKb` | {'int': 7046} |
| `chromeRendererPssKb` | {'int': 7046} |
| `chromeRenderers` | {'int': 7046} |
| `chromeTabs` | {'int': 7046} |
| `chromeTabsProbedProfiles` | {'int': 7046} |
| `chromeUtilityPssKb` | {'int': 7046} |
| `desktopPssKb` | {'int': 7046} |
| `hostPssKb` | {'int': 7046} |
| `kind` | {'str': 7046} |
| `memAvailableKb` | {'int': 7046} |
| `memTotalKb` | {'int': 7046} |
| `otherPssKb` | {'int': 7046} |
| `processes` | {'int': 7046} |
| `pssFallbackProcesses` | {'int': 7046} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7046} |
| `boundedLogPssKb` | {'int': 7046} |
| `boxNodeOtherPssKb` | {'int': 7046} |
| `cookiePersistPssKb` | {'int': 7046} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7046} |
| `execDaemonWindowProcesses` | {'int': 7046} |
| `execDaemonWindowPssKb` | {'int': 7046} |
| `kind` | {'str': 7046} |
| `playwrightServerPssKb` | {'int': 7046} |
| `playwrightWorkerPssKb` | {'int': 7046} |
| `sandHostPssKb` | {'int': 7046} |
| `sessionSyncPssKb` | {'int': 7046} |
| `supervisorPssKb` | {'int': 7046} |
| `uaGovernorPssKb` | {'int': 7046} |
| `unrecognizedNodeProcesses` | {'int': 7046} |
| `unrecognizedNodePssKb` | {'int': 7046} |
| `webBotAuthPssKb` | {'int': 7046} |
| `windowRouterPssKb` | {'int': 7046} |
| `xfcePanelPssKb` | {'int': 7046} |
| `xvfbPssKb` | {'int': 7046} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1554} |
| `kind` | {'str': 1554} |
| `source` | {'str': 1554} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7046 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
