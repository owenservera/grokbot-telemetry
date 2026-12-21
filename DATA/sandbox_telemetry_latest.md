# sandbox_telemetry_parse — 2026-12-21 16:53:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6731360 lines=14603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6567 |
| `process_role_sample` | 6567 |
| `store_fuse_start` | 1457 |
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
| `chromeBrowserPssKb` | {'int': 6567} |
| `chromeGpuPssKb` | {'int': 6567} |
| `chromeOtherPssKb` | {'int': 6567} |
| `chromeProcesses` | {'int': 6567} |
| `chromeProfiles` | {'int': 6567} |
| `chromeRendererMaxPssKb` | {'int': 6567} |
| `chromeRendererPssKb` | {'int': 6567} |
| `chromeRenderers` | {'int': 6567} |
| `chromeTabs` | {'int': 6567} |
| `chromeTabsProbedProfiles` | {'int': 6567} |
| `chromeUtilityPssKb` | {'int': 6567} |
| `desktopPssKb` | {'int': 6567} |
| `hostPssKb` | {'int': 6567} |
| `kind` | {'str': 6567} |
| `memAvailableKb` | {'int': 6567} |
| `memTotalKb` | {'int': 6567} |
| `otherPssKb` | {'int': 6567} |
| `processes` | {'int': 6567} |
| `pssFallbackProcesses` | {'int': 6567} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6567} |
| `boundedLogPssKb` | {'int': 6567} |
| `boxNodeOtherPssKb` | {'int': 6567} |
| `cookiePersistPssKb` | {'int': 6567} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6567} |
| `execDaemonWindowProcesses` | {'int': 6567} |
| `execDaemonWindowPssKb` | {'int': 6567} |
| `kind` | {'str': 6567} |
| `playwrightServerPssKb` | {'int': 6567} |
| `playwrightWorkerPssKb` | {'int': 6567} |
| `sandHostPssKb` | {'int': 6567} |
| `sessionSyncPssKb` | {'int': 6567} |
| `supervisorPssKb` | {'int': 6567} |
| `uaGovernorPssKb` | {'int': 6567} |
| `unrecognizedNodeProcesses` | {'int': 6567} |
| `unrecognizedNodePssKb` | {'int': 6567} |
| `webBotAuthPssKb` | {'int': 6567} |
| `windowRouterPssKb` | {'int': 6567} |
| `xfcePanelPssKb` | {'int': 6567} |
| `xvfbPssKb` | {'int': 6567} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1457} |
| `kind` | {'str': 1457} |
| `source` | {'str': 1457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6567 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
