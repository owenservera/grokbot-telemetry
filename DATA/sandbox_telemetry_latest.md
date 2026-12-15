# sandbox_telemetry_parse — 2026-12-15 03:21:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2193405 lines=4820
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2141 |
| `process_role_sample` | 2141 |
| `store_fuse_start` | 530 |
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
| `chromeBrowserPssKb` | {'int': 2141} |
| `chromeGpuPssKb` | {'int': 2141} |
| `chromeOtherPssKb` | {'int': 2141} |
| `chromeProcesses` | {'int': 2141} |
| `chromeProfiles` | {'int': 2141} |
| `chromeRendererMaxPssKb` | {'int': 2141} |
| `chromeRendererPssKb` | {'int': 2141} |
| `chromeRenderers` | {'int': 2141} |
| `chromeTabs` | {'int': 2141} |
| `chromeTabsProbedProfiles` | {'int': 2141} |
| `chromeUtilityPssKb` | {'int': 2141} |
| `desktopPssKb` | {'int': 2141} |
| `hostPssKb` | {'int': 2141} |
| `kind` | {'str': 2141} |
| `memAvailableKb` | {'int': 2141} |
| `memTotalKb` | {'int': 2141} |
| `otherPssKb` | {'int': 2141} |
| `processes` | {'int': 2141} |
| `pssFallbackProcesses` | {'int': 2141} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2141} |
| `boundedLogPssKb` | {'int': 2141} |
| `boxNodeOtherPssKb` | {'int': 2141} |
| `cookiePersistPssKb` | {'int': 2141} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2141} |
| `execDaemonWindowProcesses` | {'int': 2141} |
| `execDaemonWindowPssKb` | {'int': 2141} |
| `kind` | {'str': 2141} |
| `playwrightServerPssKb` | {'int': 2141} |
| `playwrightWorkerPssKb` | {'int': 2141} |
| `sandHostPssKb` | {'int': 2141} |
| `sessionSyncPssKb` | {'int': 2141} |
| `supervisorPssKb` | {'int': 2141} |
| `uaGovernorPssKb` | {'int': 2141} |
| `unrecognizedNodeProcesses` | {'int': 2141} |
| `unrecognizedNodePssKb` | {'int': 2141} |
| `webBotAuthPssKb` | {'int': 2141} |
| `windowRouterPssKb` | {'int': 2141} |
| `xfcePanelPssKb` | {'int': 2141} |
| `xvfbPssKb` | {'int': 2141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 530} |
| `kind` | {'str': 530} |
| `source` | {'str': 530} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2141 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
