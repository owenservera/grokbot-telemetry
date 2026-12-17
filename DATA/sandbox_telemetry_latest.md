# sandbox_telemetry_parse — 2026-12-17 22:39:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5191421 lines=11271
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5061 |
| `process_role_sample` | 5061 |
| `store_fuse_start` | 1139 |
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
| `chromeBrowserPssKb` | {'int': 5061} |
| `chromeGpuPssKb` | {'int': 5061} |
| `chromeOtherPssKb` | {'int': 5061} |
| `chromeProcesses` | {'int': 5061} |
| `chromeProfiles` | {'int': 5061} |
| `chromeRendererMaxPssKb` | {'int': 5061} |
| `chromeRendererPssKb` | {'int': 5061} |
| `chromeRenderers` | {'int': 5061} |
| `chromeTabs` | {'int': 5061} |
| `chromeTabsProbedProfiles` | {'int': 5061} |
| `chromeUtilityPssKb` | {'int': 5061} |
| `desktopPssKb` | {'int': 5061} |
| `hostPssKb` | {'int': 5061} |
| `kind` | {'str': 5061} |
| `memAvailableKb` | {'int': 5061} |
| `memTotalKb` | {'int': 5061} |
| `otherPssKb` | {'int': 5061} |
| `processes` | {'int': 5061} |
| `pssFallbackProcesses` | {'int': 5061} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5061} |
| `boundedLogPssKb` | {'int': 5061} |
| `boxNodeOtherPssKb` | {'int': 5061} |
| `cookiePersistPssKb` | {'int': 5061} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5061} |
| `execDaemonWindowProcesses` | {'int': 5061} |
| `execDaemonWindowPssKb` | {'int': 5061} |
| `kind` | {'str': 5061} |
| `playwrightServerPssKb` | {'int': 5061} |
| `playwrightWorkerPssKb` | {'int': 5061} |
| `sandHostPssKb` | {'int': 5061} |
| `sessionSyncPssKb` | {'int': 5061} |
| `supervisorPssKb` | {'int': 5061} |
| `uaGovernorPssKb` | {'int': 5061} |
| `unrecognizedNodeProcesses` | {'int': 5061} |
| `unrecognizedNodePssKb` | {'int': 5061} |
| `webBotAuthPssKb` | {'int': 5061} |
| `windowRouterPssKb` | {'int': 5061} |
| `xfcePanelPssKb` | {'int': 5061} |
| `xvfbPssKb` | {'int': 5061} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1139} |
| `kind` | {'str': 1139} |
| `source` | {'str': 1139} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5061 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
