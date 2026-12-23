# sandbox_telemetry_parse — 2026-12-23 05:10:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8235442 lines=17865
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8033 |
| `process_role_sample` | 8033 |
| `store_fuse_start` | 1787 |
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
| `chromeBrowserPssKb` | {'int': 8033} |
| `chromeGpuPssKb` | {'int': 8033} |
| `chromeOtherPssKb` | {'int': 8033} |
| `chromeProcesses` | {'int': 8033} |
| `chromeProfiles` | {'int': 8033} |
| `chromeRendererMaxPssKb` | {'int': 8033} |
| `chromeRendererPssKb` | {'int': 8033} |
| `chromeRenderers` | {'int': 8033} |
| `chromeTabs` | {'int': 8033} |
| `chromeTabsProbedProfiles` | {'int': 8033} |
| `chromeUtilityPssKb` | {'int': 8033} |
| `desktopPssKb` | {'int': 8033} |
| `hostPssKb` | {'int': 8033} |
| `kind` | {'str': 8033} |
| `memAvailableKb` | {'int': 8033} |
| `memTotalKb` | {'int': 8033} |
| `otherPssKb` | {'int': 8033} |
| `processes` | {'int': 8033} |
| `pssFallbackProcesses` | {'int': 8033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8033} |
| `boundedLogPssKb` | {'int': 8033} |
| `boxNodeOtherPssKb` | {'int': 8033} |
| `cookiePersistPssKb` | {'int': 8033} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8033} |
| `execDaemonWindowProcesses` | {'int': 8033} |
| `execDaemonWindowPssKb` | {'int': 8033} |
| `kind` | {'str': 8033} |
| `playwrightServerPssKb` | {'int': 8033} |
| `playwrightWorkerPssKb` | {'int': 8033} |
| `sandHostPssKb` | {'int': 8033} |
| `sessionSyncPssKb` | {'int': 8033} |
| `supervisorPssKb` | {'int': 8033} |
| `uaGovernorPssKb` | {'int': 8033} |
| `unrecognizedNodeProcesses` | {'int': 8033} |
| `unrecognizedNodePssKb` | {'int': 8033} |
| `webBotAuthPssKb` | {'int': 8033} |
| `windowRouterPssKb` | {'int': 8033} |
| `xfcePanelPssKb` | {'int': 8033} |
| `xvfbPssKb` | {'int': 8033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1787} |
| `kind` | {'str': 1787} |
| `source` | {'str': 1787} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
