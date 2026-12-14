# sandbox_telemetry_parse — 2026-12-14 20:03:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1883613 lines=4153
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1839 |
| `process_role_sample` | 1839 |
| `store_fuse_start` | 467 |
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
| `chromeBrowserPssKb` | {'int': 1839} |
| `chromeGpuPssKb` | {'int': 1839} |
| `chromeOtherPssKb` | {'int': 1839} |
| `chromeProcesses` | {'int': 1839} |
| `chromeProfiles` | {'int': 1839} |
| `chromeRendererMaxPssKb` | {'int': 1839} |
| `chromeRendererPssKb` | {'int': 1839} |
| `chromeRenderers` | {'int': 1839} |
| `chromeTabs` | {'int': 1839} |
| `chromeTabsProbedProfiles` | {'int': 1839} |
| `chromeUtilityPssKb` | {'int': 1839} |
| `desktopPssKb` | {'int': 1839} |
| `hostPssKb` | {'int': 1839} |
| `kind` | {'str': 1839} |
| `memAvailableKb` | {'int': 1839} |
| `memTotalKb` | {'int': 1839} |
| `otherPssKb` | {'int': 1839} |
| `processes` | {'int': 1839} |
| `pssFallbackProcesses` | {'int': 1839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1839} |
| `boundedLogPssKb` | {'int': 1839} |
| `boxNodeOtherPssKb` | {'int': 1839} |
| `cookiePersistPssKb` | {'int': 1839} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1839} |
| `execDaemonWindowProcesses` | {'int': 1839} |
| `execDaemonWindowPssKb` | {'int': 1839} |
| `kind` | {'str': 1839} |
| `playwrightServerPssKb` | {'int': 1839} |
| `playwrightWorkerPssKb` | {'int': 1839} |
| `sandHostPssKb` | {'int': 1839} |
| `sessionSyncPssKb` | {'int': 1839} |
| `supervisorPssKb` | {'int': 1839} |
| `uaGovernorPssKb` | {'int': 1839} |
| `unrecognizedNodeProcesses` | {'int': 1839} |
| `unrecognizedNodePssKb` | {'int': 1839} |
| `webBotAuthPssKb` | {'int': 1839} |
| `windowRouterPssKb` | {'int': 1839} |
| `xfcePanelPssKb` | {'int': 1839} |
| `xvfbPssKb` | {'int': 1839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 467} |
| `kind` | {'str': 467} |
| `source` | {'str': 467} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
