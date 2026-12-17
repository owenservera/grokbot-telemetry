# sandbox_telemetry_parse — 2026-12-17 10:23:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4636905 lines=10076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4521 |
| `process_role_sample` | 4521 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4521} |
| `chromeGpuPssKb` | {'int': 4521} |
| `chromeOtherPssKb` | {'int': 4521} |
| `chromeProcesses` | {'int': 4521} |
| `chromeProfiles` | {'int': 4521} |
| `chromeRendererMaxPssKb` | {'int': 4521} |
| `chromeRendererPssKb` | {'int': 4521} |
| `chromeRenderers` | {'int': 4521} |
| `chromeTabs` | {'int': 4521} |
| `chromeTabsProbedProfiles` | {'int': 4521} |
| `chromeUtilityPssKb` | {'int': 4521} |
| `desktopPssKb` | {'int': 4521} |
| `hostPssKb` | {'int': 4521} |
| `kind` | {'str': 4521} |
| `memAvailableKb` | {'int': 4521} |
| `memTotalKb` | {'int': 4521} |
| `otherPssKb` | {'int': 4521} |
| `processes` | {'int': 4521} |
| `pssFallbackProcesses` | {'int': 4521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4521} |
| `boundedLogPssKb` | {'int': 4521} |
| `boxNodeOtherPssKb` | {'int': 4521} |
| `cookiePersistPssKb` | {'int': 4521} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4521} |
| `execDaemonWindowProcesses` | {'int': 4521} |
| `execDaemonWindowPssKb` | {'int': 4521} |
| `kind` | {'str': 4521} |
| `playwrightServerPssKb` | {'int': 4521} |
| `playwrightWorkerPssKb` | {'int': 4521} |
| `sandHostPssKb` | {'int': 4521} |
| `sessionSyncPssKb` | {'int': 4521} |
| `supervisorPssKb` | {'int': 4521} |
| `uaGovernorPssKb` | {'int': 4521} |
| `unrecognizedNodeProcesses` | {'int': 4521} |
| `unrecognizedNodePssKb` | {'int': 4521} |
| `webBotAuthPssKb` | {'int': 4521} |
| `windowRouterPssKb` | {'int': 4521} |
| `xfcePanelPssKb` | {'int': 4521} |
| `xvfbPssKb` | {'int': 4521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
