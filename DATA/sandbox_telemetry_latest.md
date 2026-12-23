# sandbox_telemetry_parse — 2026-12-23 05:20:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8245552 lines=17885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8043 |
| `process_role_sample` | 8043 |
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
| `chromeBrowserPssKb` | {'int': 8043} |
| `chromeGpuPssKb` | {'int': 8043} |
| `chromeOtherPssKb` | {'int': 8043} |
| `chromeProcesses` | {'int': 8043} |
| `chromeProfiles` | {'int': 8043} |
| `chromeRendererMaxPssKb` | {'int': 8043} |
| `chromeRendererPssKb` | {'int': 8043} |
| `chromeRenderers` | {'int': 8043} |
| `chromeTabs` | {'int': 8043} |
| `chromeTabsProbedProfiles` | {'int': 8043} |
| `chromeUtilityPssKb` | {'int': 8043} |
| `desktopPssKb` | {'int': 8043} |
| `hostPssKb` | {'int': 8043} |
| `kind` | {'str': 8043} |
| `memAvailableKb` | {'int': 8043} |
| `memTotalKb` | {'int': 8043} |
| `otherPssKb` | {'int': 8043} |
| `processes` | {'int': 8043} |
| `pssFallbackProcesses` | {'int': 8043} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8043} |
| `boundedLogPssKb` | {'int': 8043} |
| `boxNodeOtherPssKb` | {'int': 8043} |
| `cookiePersistPssKb` | {'int': 8043} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8043} |
| `execDaemonWindowProcesses` | {'int': 8043} |
| `execDaemonWindowPssKb` | {'int': 8043} |
| `kind` | {'str': 8043} |
| `playwrightServerPssKb` | {'int': 8043} |
| `playwrightWorkerPssKb` | {'int': 8043} |
| `sandHostPssKb` | {'int': 8043} |
| `sessionSyncPssKb` | {'int': 8043} |
| `supervisorPssKb` | {'int': 8043} |
| `uaGovernorPssKb` | {'int': 8043} |
| `unrecognizedNodeProcesses` | {'int': 8043} |
| `unrecognizedNodePssKb` | {'int': 8043} |
| `webBotAuthPssKb` | {'int': 8043} |
| `windowRouterPssKb` | {'int': 8043} |
| `xfcePanelPssKb` | {'int': 8043} |
| `xvfbPssKb` | {'int': 8043} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1787} |
| `kind` | {'str': 1787} |
| `source` | {'str': 1787} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8043 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
