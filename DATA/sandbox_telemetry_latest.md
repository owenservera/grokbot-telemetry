# sandbox_telemetry_parse — 2026-12-17 00:50:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4200633 lines=9139
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4096 |
| `process_role_sample` | 4096 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4096} |
| `chromeGpuPssKb` | {'int': 4096} |
| `chromeOtherPssKb` | {'int': 4096} |
| `chromeProcesses` | {'int': 4096} |
| `chromeProfiles` | {'int': 4096} |
| `chromeRendererMaxPssKb` | {'int': 4096} |
| `chromeRendererPssKb` | {'int': 4096} |
| `chromeRenderers` | {'int': 4096} |
| `chromeTabs` | {'int': 4096} |
| `chromeTabsProbedProfiles` | {'int': 4096} |
| `chromeUtilityPssKb` | {'int': 4096} |
| `desktopPssKb` | {'int': 4096} |
| `hostPssKb` | {'int': 4096} |
| `kind` | {'str': 4096} |
| `memAvailableKb` | {'int': 4096} |
| `memTotalKb` | {'int': 4096} |
| `otherPssKb` | {'int': 4096} |
| `processes` | {'int': 4096} |
| `pssFallbackProcesses` | {'int': 4096} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4096} |
| `boundedLogPssKb` | {'int': 4096} |
| `boxNodeOtherPssKb` | {'int': 4096} |
| `cookiePersistPssKb` | {'int': 4096} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4096} |
| `execDaemonWindowProcesses` | {'int': 4096} |
| `execDaemonWindowPssKb` | {'int': 4096} |
| `kind` | {'str': 4096} |
| `playwrightServerPssKb` | {'int': 4096} |
| `playwrightWorkerPssKb` | {'int': 4096} |
| `sandHostPssKb` | {'int': 4096} |
| `sessionSyncPssKb` | {'int': 4096} |
| `supervisorPssKb` | {'int': 4096} |
| `uaGovernorPssKb` | {'int': 4096} |
| `unrecognizedNodeProcesses` | {'int': 4096} |
| `unrecognizedNodePssKb` | {'int': 4096} |
| `webBotAuthPssKb` | {'int': 4096} |
| `windowRouterPssKb` | {'int': 4096} |
| `xfcePanelPssKb` | {'int': 4096} |
| `xvfbPssKb` | {'int': 4096} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4096 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
