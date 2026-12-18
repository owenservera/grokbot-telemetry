# sandbox_telemetry_parse — 2026-12-18 21:51:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6175335 lines=13402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6023 |
| `process_role_sample` | 6023 |
| `store_fuse_start` | 1346 |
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
| `chromeBrowserPssKb` | {'int': 6023} |
| `chromeGpuPssKb` | {'int': 6023} |
| `chromeOtherPssKb` | {'int': 6023} |
| `chromeProcesses` | {'int': 6023} |
| `chromeProfiles` | {'int': 6023} |
| `chromeRendererMaxPssKb` | {'int': 6023} |
| `chromeRendererPssKb` | {'int': 6023} |
| `chromeRenderers` | {'int': 6023} |
| `chromeTabs` | {'int': 6023} |
| `chromeTabsProbedProfiles` | {'int': 6023} |
| `chromeUtilityPssKb` | {'int': 6023} |
| `desktopPssKb` | {'int': 6023} |
| `hostPssKb` | {'int': 6023} |
| `kind` | {'str': 6023} |
| `memAvailableKb` | {'int': 6023} |
| `memTotalKb` | {'int': 6023} |
| `otherPssKb` | {'int': 6023} |
| `processes` | {'int': 6023} |
| `pssFallbackProcesses` | {'int': 6023} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6023} |
| `boundedLogPssKb` | {'int': 6023} |
| `boxNodeOtherPssKb` | {'int': 6023} |
| `cookiePersistPssKb` | {'int': 6023} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6023} |
| `execDaemonWindowProcesses` | {'int': 6023} |
| `execDaemonWindowPssKb` | {'int': 6023} |
| `kind` | {'str': 6023} |
| `playwrightServerPssKb` | {'int': 6023} |
| `playwrightWorkerPssKb` | {'int': 6023} |
| `sandHostPssKb` | {'int': 6023} |
| `sessionSyncPssKb` | {'int': 6023} |
| `supervisorPssKb` | {'int': 6023} |
| `uaGovernorPssKb` | {'int': 6023} |
| `unrecognizedNodeProcesses` | {'int': 6023} |
| `unrecognizedNodePssKb` | {'int': 6023} |
| `webBotAuthPssKb` | {'int': 6023} |
| `windowRouterPssKb` | {'int': 6023} |
| `xfcePanelPssKb` | {'int': 6023} |
| `xvfbPssKb` | {'int': 6023} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1346} |
| `kind` | {'str': 1346} |
| `source` | {'str': 1346} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6023 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
