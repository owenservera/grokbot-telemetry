# sandbox_telemetry_parse — 2026-12-15 11:07:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2526597 lines=5546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2465 |
| `process_role_sample` | 2465 |
| `store_fuse_start` | 608 |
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
| `chromeBrowserPssKb` | {'int': 2465} |
| `chromeGpuPssKb` | {'int': 2465} |
| `chromeOtherPssKb` | {'int': 2465} |
| `chromeProcesses` | {'int': 2465} |
| `chromeProfiles` | {'int': 2465} |
| `chromeRendererMaxPssKb` | {'int': 2465} |
| `chromeRendererPssKb` | {'int': 2465} |
| `chromeRenderers` | {'int': 2465} |
| `chromeTabs` | {'int': 2465} |
| `chromeTabsProbedProfiles` | {'int': 2465} |
| `chromeUtilityPssKb` | {'int': 2465} |
| `desktopPssKb` | {'int': 2465} |
| `hostPssKb` | {'int': 2465} |
| `kind` | {'str': 2465} |
| `memAvailableKb` | {'int': 2465} |
| `memTotalKb` | {'int': 2465} |
| `otherPssKb` | {'int': 2465} |
| `processes` | {'int': 2465} |
| `pssFallbackProcesses` | {'int': 2465} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2465} |
| `boundedLogPssKb` | {'int': 2465} |
| `boxNodeOtherPssKb` | {'int': 2465} |
| `cookiePersistPssKb` | {'int': 2465} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2465} |
| `execDaemonWindowProcesses` | {'int': 2465} |
| `execDaemonWindowPssKb` | {'int': 2465} |
| `kind` | {'str': 2465} |
| `playwrightServerPssKb` | {'int': 2465} |
| `playwrightWorkerPssKb` | {'int': 2465} |
| `sandHostPssKb` | {'int': 2465} |
| `sessionSyncPssKb` | {'int': 2465} |
| `supervisorPssKb` | {'int': 2465} |
| `uaGovernorPssKb` | {'int': 2465} |
| `unrecognizedNodeProcesses` | {'int': 2465} |
| `unrecognizedNodePssKb` | {'int': 2465} |
| `webBotAuthPssKb` | {'int': 2465} |
| `windowRouterPssKb` | {'int': 2465} |
| `xfcePanelPssKb` | {'int': 2465} |
| `xvfbPssKb` | {'int': 2465} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 608} |
| `kind` | {'str': 608} |
| `source` | {'str': 608} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2465 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
