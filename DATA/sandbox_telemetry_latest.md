# sandbox_telemetry_parse — 2026-12-22 18:10:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7785943 lines=16890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7596 |
| `process_role_sample` | 7596 |
| `store_fuse_start` | 1686 |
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
| `chromeBrowserPssKb` | {'int': 7596} |
| `chromeGpuPssKb` | {'int': 7596} |
| `chromeOtherPssKb` | {'int': 7596} |
| `chromeProcesses` | {'int': 7596} |
| `chromeProfiles` | {'int': 7596} |
| `chromeRendererMaxPssKb` | {'int': 7596} |
| `chromeRendererPssKb` | {'int': 7596} |
| `chromeRenderers` | {'int': 7596} |
| `chromeTabs` | {'int': 7596} |
| `chromeTabsProbedProfiles` | {'int': 7596} |
| `chromeUtilityPssKb` | {'int': 7596} |
| `desktopPssKb` | {'int': 7596} |
| `hostPssKb` | {'int': 7596} |
| `kind` | {'str': 7596} |
| `memAvailableKb` | {'int': 7596} |
| `memTotalKb` | {'int': 7596} |
| `otherPssKb` | {'int': 7596} |
| `processes` | {'int': 7596} |
| `pssFallbackProcesses` | {'int': 7596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7596} |
| `boundedLogPssKb` | {'int': 7596} |
| `boxNodeOtherPssKb` | {'int': 7596} |
| `cookiePersistPssKb` | {'int': 7596} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7596} |
| `execDaemonWindowProcesses` | {'int': 7596} |
| `execDaemonWindowPssKb` | {'int': 7596} |
| `kind` | {'str': 7596} |
| `playwrightServerPssKb` | {'int': 7596} |
| `playwrightWorkerPssKb` | {'int': 7596} |
| `sandHostPssKb` | {'int': 7596} |
| `sessionSyncPssKb` | {'int': 7596} |
| `supervisorPssKb` | {'int': 7596} |
| `uaGovernorPssKb` | {'int': 7596} |
| `unrecognizedNodeProcesses` | {'int': 7596} |
| `unrecognizedNodePssKb` | {'int': 7596} |
| `webBotAuthPssKb` | {'int': 7596} |
| `windowRouterPssKb` | {'int': 7596} |
| `xfcePanelPssKb` | {'int': 7596} |
| `xvfbPssKb` | {'int': 7596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1686} |
| `kind` | {'str': 1686} |
| `source` | {'str': 1686} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
