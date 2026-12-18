# sandbox_telemetry_parse — 2026-12-18 15:33:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5913183 lines=12829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5767 |
| `process_role_sample` | 5767 |
| `store_fuse_start` | 1285 |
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
| `chromeBrowserPssKb` | {'int': 5767} |
| `chromeGpuPssKb` | {'int': 5767} |
| `chromeOtherPssKb` | {'int': 5767} |
| `chromeProcesses` | {'int': 5767} |
| `chromeProfiles` | {'int': 5767} |
| `chromeRendererMaxPssKb` | {'int': 5767} |
| `chromeRendererPssKb` | {'int': 5767} |
| `chromeRenderers` | {'int': 5767} |
| `chromeTabs` | {'int': 5767} |
| `chromeTabsProbedProfiles` | {'int': 5767} |
| `chromeUtilityPssKb` | {'int': 5767} |
| `desktopPssKb` | {'int': 5767} |
| `hostPssKb` | {'int': 5767} |
| `kind` | {'str': 5767} |
| `memAvailableKb` | {'int': 5767} |
| `memTotalKb` | {'int': 5767} |
| `otherPssKb` | {'int': 5767} |
| `processes` | {'int': 5767} |
| `pssFallbackProcesses` | {'int': 5767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5767} |
| `boundedLogPssKb` | {'int': 5767} |
| `boxNodeOtherPssKb` | {'int': 5767} |
| `cookiePersistPssKb` | {'int': 5767} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5767} |
| `execDaemonWindowProcesses` | {'int': 5767} |
| `execDaemonWindowPssKb` | {'int': 5767} |
| `kind` | {'str': 5767} |
| `playwrightServerPssKb` | {'int': 5767} |
| `playwrightWorkerPssKb` | {'int': 5767} |
| `sandHostPssKb` | {'int': 5767} |
| `sessionSyncPssKb` | {'int': 5767} |
| `supervisorPssKb` | {'int': 5767} |
| `uaGovernorPssKb` | {'int': 5767} |
| `unrecognizedNodeProcesses` | {'int': 5767} |
| `unrecognizedNodePssKb` | {'int': 5767} |
| `webBotAuthPssKb` | {'int': 5767} |
| `windowRouterPssKb` | {'int': 5767} |
| `xfcePanelPssKb` | {'int': 5767} |
| `xvfbPssKb` | {'int': 5767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1285} |
| `kind` | {'str': 1285} |
| `source` | {'str': 1285} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
