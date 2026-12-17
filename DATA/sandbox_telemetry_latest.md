# sandbox_telemetry_parse — 2026-12-17 07:18:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4492526 lines=9770
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4380 |
| `process_role_sample` | 4380 |
| `store_fuse_start` | 1000 |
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
| `chromeBrowserPssKb` | {'int': 4380} |
| `chromeGpuPssKb` | {'int': 4380} |
| `chromeOtherPssKb` | {'int': 4380} |
| `chromeProcesses` | {'int': 4380} |
| `chromeProfiles` | {'int': 4380} |
| `chromeRendererMaxPssKb` | {'int': 4380} |
| `chromeRendererPssKb` | {'int': 4380} |
| `chromeRenderers` | {'int': 4380} |
| `chromeTabs` | {'int': 4380} |
| `chromeTabsProbedProfiles` | {'int': 4380} |
| `chromeUtilityPssKb` | {'int': 4380} |
| `desktopPssKb` | {'int': 4380} |
| `hostPssKb` | {'int': 4380} |
| `kind` | {'str': 4380} |
| `memAvailableKb` | {'int': 4380} |
| `memTotalKb` | {'int': 4380} |
| `otherPssKb` | {'int': 4380} |
| `processes` | {'int': 4380} |
| `pssFallbackProcesses` | {'int': 4380} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4380} |
| `boundedLogPssKb` | {'int': 4380} |
| `boxNodeOtherPssKb` | {'int': 4380} |
| `cookiePersistPssKb` | {'int': 4380} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4380} |
| `execDaemonWindowProcesses` | {'int': 4380} |
| `execDaemonWindowPssKb` | {'int': 4380} |
| `kind` | {'str': 4380} |
| `playwrightServerPssKb` | {'int': 4380} |
| `playwrightWorkerPssKb` | {'int': 4380} |
| `sandHostPssKb` | {'int': 4380} |
| `sessionSyncPssKb` | {'int': 4380} |
| `supervisorPssKb` | {'int': 4380} |
| `uaGovernorPssKb` | {'int': 4380} |
| `unrecognizedNodeProcesses` | {'int': 4380} |
| `unrecognizedNodePssKb` | {'int': 4380} |
| `webBotAuthPssKb` | {'int': 4380} |
| `windowRouterPssKb` | {'int': 4380} |
| `xfcePanelPssKb` | {'int': 4380} |
| `xvfbPssKb` | {'int': 4380} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1000} |
| `kind` | {'str': 1000} |
| `source` | {'str': 1000} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4380 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
