# sandbox_telemetry_parse — 2026-12-18 01:14:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5300167 lines=11504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5167 |
| `process_role_sample` | 5167 |
| `store_fuse_start` | 1160 |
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
| `chromeBrowserPssKb` | {'int': 5167} |
| `chromeGpuPssKb` | {'int': 5167} |
| `chromeOtherPssKb` | {'int': 5167} |
| `chromeProcesses` | {'int': 5167} |
| `chromeProfiles` | {'int': 5167} |
| `chromeRendererMaxPssKb` | {'int': 5167} |
| `chromeRendererPssKb` | {'int': 5167} |
| `chromeRenderers` | {'int': 5167} |
| `chromeTabs` | {'int': 5167} |
| `chromeTabsProbedProfiles` | {'int': 5167} |
| `chromeUtilityPssKb` | {'int': 5167} |
| `desktopPssKb` | {'int': 5167} |
| `hostPssKb` | {'int': 5167} |
| `kind` | {'str': 5167} |
| `memAvailableKb` | {'int': 5167} |
| `memTotalKb` | {'int': 5167} |
| `otherPssKb` | {'int': 5167} |
| `processes` | {'int': 5167} |
| `pssFallbackProcesses` | {'int': 5167} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5167} |
| `boundedLogPssKb` | {'int': 5167} |
| `boxNodeOtherPssKb` | {'int': 5167} |
| `cookiePersistPssKb` | {'int': 5167} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5167} |
| `execDaemonWindowProcesses` | {'int': 5167} |
| `execDaemonWindowPssKb` | {'int': 5167} |
| `kind` | {'str': 5167} |
| `playwrightServerPssKb` | {'int': 5167} |
| `playwrightWorkerPssKb` | {'int': 5167} |
| `sandHostPssKb` | {'int': 5167} |
| `sessionSyncPssKb` | {'int': 5167} |
| `supervisorPssKb` | {'int': 5167} |
| `uaGovernorPssKb` | {'int': 5167} |
| `unrecognizedNodeProcesses` | {'int': 5167} |
| `unrecognizedNodePssKb` | {'int': 5167} |
| `webBotAuthPssKb` | {'int': 5167} |
| `windowRouterPssKb` | {'int': 5167} |
| `xfcePanelPssKb` | {'int': 5167} |
| `xvfbPssKb` | {'int': 5167} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1160} |
| `kind` | {'str': 1160} |
| `source` | {'str': 1160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5167 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
