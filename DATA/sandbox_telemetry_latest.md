# sandbox_telemetry_parse — 2026-12-21 17:54:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6779146 lines=14702
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6614 |
| `process_role_sample` | 6614 |
| `store_fuse_start` | 1462 |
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
| `chromeBrowserPssKb` | {'int': 6614} |
| `chromeGpuPssKb` | {'int': 6614} |
| `chromeOtherPssKb` | {'int': 6614} |
| `chromeProcesses` | {'int': 6614} |
| `chromeProfiles` | {'int': 6614} |
| `chromeRendererMaxPssKb` | {'int': 6614} |
| `chromeRendererPssKb` | {'int': 6614} |
| `chromeRenderers` | {'int': 6614} |
| `chromeTabs` | {'int': 6614} |
| `chromeTabsProbedProfiles` | {'int': 6614} |
| `chromeUtilityPssKb` | {'int': 6614} |
| `desktopPssKb` | {'int': 6614} |
| `hostPssKb` | {'int': 6614} |
| `kind` | {'str': 6614} |
| `memAvailableKb` | {'int': 6614} |
| `memTotalKb` | {'int': 6614} |
| `otherPssKb` | {'int': 6614} |
| `processes` | {'int': 6614} |
| `pssFallbackProcesses` | {'int': 6614} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6614} |
| `boundedLogPssKb` | {'int': 6614} |
| `boxNodeOtherPssKb` | {'int': 6614} |
| `cookiePersistPssKb` | {'int': 6614} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6614} |
| `execDaemonWindowProcesses` | {'int': 6614} |
| `execDaemonWindowPssKb` | {'int': 6614} |
| `kind` | {'str': 6614} |
| `playwrightServerPssKb` | {'int': 6614} |
| `playwrightWorkerPssKb` | {'int': 6614} |
| `sandHostPssKb` | {'int': 6614} |
| `sessionSyncPssKb` | {'int': 6614} |
| `supervisorPssKb` | {'int': 6614} |
| `uaGovernorPssKb` | {'int': 6614} |
| `unrecognizedNodeProcesses` | {'int': 6614} |
| `unrecognizedNodePssKb` | {'int': 6614} |
| `webBotAuthPssKb` | {'int': 6614} |
| `windowRouterPssKb` | {'int': 6614} |
| `xfcePanelPssKb` | {'int': 6614} |
| `xvfbPssKb` | {'int': 6614} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1462} |
| `kind` | {'str': 1462} |
| `source` | {'str': 1462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6614 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
