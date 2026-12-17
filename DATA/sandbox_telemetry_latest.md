# sandbox_telemetry_parse — 2026-12-17 06:53:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4472009 lines=9726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4360 |
| `process_role_sample` | 4360 |
| `store_fuse_start` | 996 |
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
| `chromeBrowserPssKb` | {'int': 4360} |
| `chromeGpuPssKb` | {'int': 4360} |
| `chromeOtherPssKb` | {'int': 4360} |
| `chromeProcesses` | {'int': 4360} |
| `chromeProfiles` | {'int': 4360} |
| `chromeRendererMaxPssKb` | {'int': 4360} |
| `chromeRendererPssKb` | {'int': 4360} |
| `chromeRenderers` | {'int': 4360} |
| `chromeTabs` | {'int': 4360} |
| `chromeTabsProbedProfiles` | {'int': 4360} |
| `chromeUtilityPssKb` | {'int': 4360} |
| `desktopPssKb` | {'int': 4360} |
| `hostPssKb` | {'int': 4360} |
| `kind` | {'str': 4360} |
| `memAvailableKb` | {'int': 4360} |
| `memTotalKb` | {'int': 4360} |
| `otherPssKb` | {'int': 4360} |
| `processes` | {'int': 4360} |
| `pssFallbackProcesses` | {'int': 4360} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4360} |
| `boundedLogPssKb` | {'int': 4360} |
| `boxNodeOtherPssKb` | {'int': 4360} |
| `cookiePersistPssKb` | {'int': 4360} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4360} |
| `execDaemonWindowProcesses` | {'int': 4360} |
| `execDaemonWindowPssKb` | {'int': 4360} |
| `kind` | {'str': 4360} |
| `playwrightServerPssKb` | {'int': 4360} |
| `playwrightWorkerPssKb` | {'int': 4360} |
| `sandHostPssKb` | {'int': 4360} |
| `sessionSyncPssKb` | {'int': 4360} |
| `supervisorPssKb` | {'int': 4360} |
| `uaGovernorPssKb` | {'int': 4360} |
| `unrecognizedNodeProcesses` | {'int': 4360} |
| `unrecognizedNodePssKb` | {'int': 4360} |
| `webBotAuthPssKb` | {'int': 4360} |
| `windowRouterPssKb` | {'int': 4360} |
| `xfcePanelPssKb` | {'int': 4360} |
| `xvfbPssKb` | {'int': 4360} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 996} |
| `kind` | {'str': 996} |
| `source` | {'str': 996} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4360 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
