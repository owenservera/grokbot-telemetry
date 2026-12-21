# sandbox_telemetry_parse — 2026-12-22 00:17:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7058770 lines=15304
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6888 |
| `process_role_sample` | 6888 |
| `store_fuse_start` | 1516 |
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
| `chromeBrowserPssKb` | {'int': 6888} |
| `chromeGpuPssKb` | {'int': 6888} |
| `chromeOtherPssKb` | {'int': 6888} |
| `chromeProcesses` | {'int': 6888} |
| `chromeProfiles` | {'int': 6888} |
| `chromeRendererMaxPssKb` | {'int': 6888} |
| `chromeRendererPssKb` | {'int': 6888} |
| `chromeRenderers` | {'int': 6888} |
| `chromeTabs` | {'int': 6888} |
| `chromeTabsProbedProfiles` | {'int': 6888} |
| `chromeUtilityPssKb` | {'int': 6888} |
| `desktopPssKb` | {'int': 6888} |
| `hostPssKb` | {'int': 6888} |
| `kind` | {'str': 6888} |
| `memAvailableKb` | {'int': 6888} |
| `memTotalKb` | {'int': 6888} |
| `otherPssKb` | {'int': 6888} |
| `processes` | {'int': 6888} |
| `pssFallbackProcesses` | {'int': 6888} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6888} |
| `boundedLogPssKb` | {'int': 6888} |
| `boxNodeOtherPssKb` | {'int': 6888} |
| `cookiePersistPssKb` | {'int': 6888} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6888} |
| `execDaemonWindowProcesses` | {'int': 6888} |
| `execDaemonWindowPssKb` | {'int': 6888} |
| `kind` | {'str': 6888} |
| `playwrightServerPssKb` | {'int': 6888} |
| `playwrightWorkerPssKb` | {'int': 6888} |
| `sandHostPssKb` | {'int': 6888} |
| `sessionSyncPssKb` | {'int': 6888} |
| `supervisorPssKb` | {'int': 6888} |
| `uaGovernorPssKb` | {'int': 6888} |
| `unrecognizedNodeProcesses` | {'int': 6888} |
| `unrecognizedNodePssKb` | {'int': 6888} |
| `webBotAuthPssKb` | {'int': 6888} |
| `windowRouterPssKb` | {'int': 6888} |
| `xfcePanelPssKb` | {'int': 6888} |
| `xvfbPssKb` | {'int': 6888} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1516} |
| `kind` | {'str': 1516} |
| `source` | {'str': 1516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6888 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
