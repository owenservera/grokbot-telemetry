# sandbox_telemetry_parse — 2026-12-21 21:20:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6929094 lines=15024
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6761 |
| `process_role_sample` | 6761 |
| `store_fuse_start` | 1490 |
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
| `chromeBrowserPssKb` | {'int': 6761} |
| `chromeGpuPssKb` | {'int': 6761} |
| `chromeOtherPssKb` | {'int': 6761} |
| `chromeProcesses` | {'int': 6761} |
| `chromeProfiles` | {'int': 6761} |
| `chromeRendererMaxPssKb` | {'int': 6761} |
| `chromeRendererPssKb` | {'int': 6761} |
| `chromeRenderers` | {'int': 6761} |
| `chromeTabs` | {'int': 6761} |
| `chromeTabsProbedProfiles` | {'int': 6761} |
| `chromeUtilityPssKb` | {'int': 6761} |
| `desktopPssKb` | {'int': 6761} |
| `hostPssKb` | {'int': 6761} |
| `kind` | {'str': 6761} |
| `memAvailableKb` | {'int': 6761} |
| `memTotalKb` | {'int': 6761} |
| `otherPssKb` | {'int': 6761} |
| `processes` | {'int': 6761} |
| `pssFallbackProcesses` | {'int': 6761} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6761} |
| `boundedLogPssKb` | {'int': 6761} |
| `boxNodeOtherPssKb` | {'int': 6761} |
| `cookiePersistPssKb` | {'int': 6761} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6761} |
| `execDaemonWindowProcesses` | {'int': 6761} |
| `execDaemonWindowPssKb` | {'int': 6761} |
| `kind` | {'str': 6761} |
| `playwrightServerPssKb` | {'int': 6761} |
| `playwrightWorkerPssKb` | {'int': 6761} |
| `sandHostPssKb` | {'int': 6761} |
| `sessionSyncPssKb` | {'int': 6761} |
| `supervisorPssKb` | {'int': 6761} |
| `uaGovernorPssKb` | {'int': 6761} |
| `unrecognizedNodeProcesses` | {'int': 6761} |
| `unrecognizedNodePssKb` | {'int': 6761} |
| `webBotAuthPssKb` | {'int': 6761} |
| `windowRouterPssKb` | {'int': 6761} |
| `xfcePanelPssKb` | {'int': 6761} |
| `xvfbPssKb` | {'int': 6761} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1490} |
| `kind` | {'str': 1490} |
| `source` | {'str': 1490} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6761 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
