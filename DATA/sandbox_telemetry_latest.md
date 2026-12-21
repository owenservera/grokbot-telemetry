# sandbox_telemetry_parse — 2026-12-21 23:07:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7006658 lines=15191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6837 |
| `process_role_sample` | 6837 |
| `store_fuse_start` | 1505 |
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
| `chromeBrowserPssKb` | {'int': 6837} |
| `chromeGpuPssKb` | {'int': 6837} |
| `chromeOtherPssKb` | {'int': 6837} |
| `chromeProcesses` | {'int': 6837} |
| `chromeProfiles` | {'int': 6837} |
| `chromeRendererMaxPssKb` | {'int': 6837} |
| `chromeRendererPssKb` | {'int': 6837} |
| `chromeRenderers` | {'int': 6837} |
| `chromeTabs` | {'int': 6837} |
| `chromeTabsProbedProfiles` | {'int': 6837} |
| `chromeUtilityPssKb` | {'int': 6837} |
| `desktopPssKb` | {'int': 6837} |
| `hostPssKb` | {'int': 6837} |
| `kind` | {'str': 6837} |
| `memAvailableKb` | {'int': 6837} |
| `memTotalKb` | {'int': 6837} |
| `otherPssKb` | {'int': 6837} |
| `processes` | {'int': 6837} |
| `pssFallbackProcesses` | {'int': 6837} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6837} |
| `boundedLogPssKb` | {'int': 6837} |
| `boxNodeOtherPssKb` | {'int': 6837} |
| `cookiePersistPssKb` | {'int': 6837} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6837} |
| `execDaemonWindowProcesses` | {'int': 6837} |
| `execDaemonWindowPssKb` | {'int': 6837} |
| `kind` | {'str': 6837} |
| `playwrightServerPssKb` | {'int': 6837} |
| `playwrightWorkerPssKb` | {'int': 6837} |
| `sandHostPssKb` | {'int': 6837} |
| `sessionSyncPssKb` | {'int': 6837} |
| `supervisorPssKb` | {'int': 6837} |
| `uaGovernorPssKb` | {'int': 6837} |
| `unrecognizedNodeProcesses` | {'int': 6837} |
| `unrecognizedNodePssKb` | {'int': 6837} |
| `webBotAuthPssKb` | {'int': 6837} |
| `windowRouterPssKb` | {'int': 6837} |
| `xfcePanelPssKb` | {'int': 6837} |
| `xvfbPssKb` | {'int': 6837} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1505} |
| `kind` | {'str': 1505} |
| `source` | {'str': 1505} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6837 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
