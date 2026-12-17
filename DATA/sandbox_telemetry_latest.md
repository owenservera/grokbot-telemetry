# sandbox_telemetry_parse — 2026-12-17 13:13:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4776204 lines=10372
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4657 |
| `process_role_sample` | 4657 |
| `store_fuse_start` | 1048 |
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
| `chromeBrowserPssKb` | {'int': 4657} |
| `chromeGpuPssKb` | {'int': 4657} |
| `chromeOtherPssKb` | {'int': 4657} |
| `chromeProcesses` | {'int': 4657} |
| `chromeProfiles` | {'int': 4657} |
| `chromeRendererMaxPssKb` | {'int': 4657} |
| `chromeRendererPssKb` | {'int': 4657} |
| `chromeRenderers` | {'int': 4657} |
| `chromeTabs` | {'int': 4657} |
| `chromeTabsProbedProfiles` | {'int': 4657} |
| `chromeUtilityPssKb` | {'int': 4657} |
| `desktopPssKb` | {'int': 4657} |
| `hostPssKb` | {'int': 4657} |
| `kind` | {'str': 4657} |
| `memAvailableKb` | {'int': 4657} |
| `memTotalKb` | {'int': 4657} |
| `otherPssKb` | {'int': 4657} |
| `processes` | {'int': 4657} |
| `pssFallbackProcesses` | {'int': 4657} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4657} |
| `boundedLogPssKb` | {'int': 4657} |
| `boxNodeOtherPssKb` | {'int': 4657} |
| `cookiePersistPssKb` | {'int': 4657} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4657} |
| `execDaemonWindowProcesses` | {'int': 4657} |
| `execDaemonWindowPssKb` | {'int': 4657} |
| `kind` | {'str': 4657} |
| `playwrightServerPssKb` | {'int': 4657} |
| `playwrightWorkerPssKb` | {'int': 4657} |
| `sandHostPssKb` | {'int': 4657} |
| `sessionSyncPssKb` | {'int': 4657} |
| `supervisorPssKb` | {'int': 4657} |
| `uaGovernorPssKb` | {'int': 4657} |
| `unrecognizedNodeProcesses` | {'int': 4657} |
| `unrecognizedNodePssKb` | {'int': 4657} |
| `webBotAuthPssKb` | {'int': 4657} |
| `windowRouterPssKb` | {'int': 4657} |
| `xfcePanelPssKb` | {'int': 4657} |
| `xvfbPssKb` | {'int': 4657} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1048} |
| `kind` | {'str': 1048} |
| `source` | {'str': 1048} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4657 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
