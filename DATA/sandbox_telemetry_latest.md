# sandbox_telemetry_parse — 2026-12-22 00:13:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7055754 lines=15298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6885 |
| `process_role_sample` | 6885 |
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
| `chromeBrowserPssKb` | {'int': 6885} |
| `chromeGpuPssKb` | {'int': 6885} |
| `chromeOtherPssKb` | {'int': 6885} |
| `chromeProcesses` | {'int': 6885} |
| `chromeProfiles` | {'int': 6885} |
| `chromeRendererMaxPssKb` | {'int': 6885} |
| `chromeRendererPssKb` | {'int': 6885} |
| `chromeRenderers` | {'int': 6885} |
| `chromeTabs` | {'int': 6885} |
| `chromeTabsProbedProfiles` | {'int': 6885} |
| `chromeUtilityPssKb` | {'int': 6885} |
| `desktopPssKb` | {'int': 6885} |
| `hostPssKb` | {'int': 6885} |
| `kind` | {'str': 6885} |
| `memAvailableKb` | {'int': 6885} |
| `memTotalKb` | {'int': 6885} |
| `otherPssKb` | {'int': 6885} |
| `processes` | {'int': 6885} |
| `pssFallbackProcesses` | {'int': 6885} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6885} |
| `boundedLogPssKb` | {'int': 6885} |
| `boxNodeOtherPssKb` | {'int': 6885} |
| `cookiePersistPssKb` | {'int': 6885} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6885} |
| `execDaemonWindowProcesses` | {'int': 6885} |
| `execDaemonWindowPssKb` | {'int': 6885} |
| `kind` | {'str': 6885} |
| `playwrightServerPssKb` | {'int': 6885} |
| `playwrightWorkerPssKb` | {'int': 6885} |
| `sandHostPssKb` | {'int': 6885} |
| `sessionSyncPssKb` | {'int': 6885} |
| `supervisorPssKb` | {'int': 6885} |
| `uaGovernorPssKb` | {'int': 6885} |
| `unrecognizedNodeProcesses` | {'int': 6885} |
| `unrecognizedNodePssKb` | {'int': 6885} |
| `webBotAuthPssKb` | {'int': 6885} |
| `windowRouterPssKb` | {'int': 6885} |
| `xfcePanelPssKb` | {'int': 6885} |
| `xvfbPssKb` | {'int': 6885} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1516} |
| `kind` | {'str': 1516} |
| `source` | {'str': 1516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6885 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
