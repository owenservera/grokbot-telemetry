# sandbox_telemetry_parse — 2026-12-18 11:18:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5750042 lines=12468
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5608 |
| `process_role_sample` | 5608 |
| `store_fuse_start` | 1242 |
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
| `chromeBrowserPssKb` | {'int': 5608} |
| `chromeGpuPssKb` | {'int': 5608} |
| `chromeOtherPssKb` | {'int': 5608} |
| `chromeProcesses` | {'int': 5608} |
| `chromeProfiles` | {'int': 5608} |
| `chromeRendererMaxPssKb` | {'int': 5608} |
| `chromeRendererPssKb` | {'int': 5608} |
| `chromeRenderers` | {'int': 5608} |
| `chromeTabs` | {'int': 5608} |
| `chromeTabsProbedProfiles` | {'int': 5608} |
| `chromeUtilityPssKb` | {'int': 5608} |
| `desktopPssKb` | {'int': 5608} |
| `hostPssKb` | {'int': 5608} |
| `kind` | {'str': 5608} |
| `memAvailableKb` | {'int': 5608} |
| `memTotalKb` | {'int': 5608} |
| `otherPssKb` | {'int': 5608} |
| `processes` | {'int': 5608} |
| `pssFallbackProcesses` | {'int': 5608} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5608} |
| `boundedLogPssKb` | {'int': 5608} |
| `boxNodeOtherPssKb` | {'int': 5608} |
| `cookiePersistPssKb` | {'int': 5608} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5608} |
| `execDaemonWindowProcesses` | {'int': 5608} |
| `execDaemonWindowPssKb` | {'int': 5608} |
| `kind` | {'str': 5608} |
| `playwrightServerPssKb` | {'int': 5608} |
| `playwrightWorkerPssKb` | {'int': 5608} |
| `sandHostPssKb` | {'int': 5608} |
| `sessionSyncPssKb` | {'int': 5608} |
| `supervisorPssKb` | {'int': 5608} |
| `uaGovernorPssKb` | {'int': 5608} |
| `unrecognizedNodeProcesses` | {'int': 5608} |
| `unrecognizedNodePssKb` | {'int': 5608} |
| `webBotAuthPssKb` | {'int': 5608} |
| `windowRouterPssKb` | {'int': 5608} |
| `xfcePanelPssKb` | {'int': 5608} |
| `xvfbPssKb` | {'int': 5608} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1242} |
| `kind` | {'str': 1242} |
| `source` | {'str': 1242} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5608 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
