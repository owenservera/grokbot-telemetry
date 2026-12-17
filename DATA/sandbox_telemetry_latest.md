# sandbox_telemetry_parse — 2026-12-17 10:34:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4647024 lines=10096
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4531 |
| `process_role_sample` | 4531 |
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
| `chromeBrowserPssKb` | {'int': 4531} |
| `chromeGpuPssKb` | {'int': 4531} |
| `chromeOtherPssKb` | {'int': 4531} |
| `chromeProcesses` | {'int': 4531} |
| `chromeProfiles` | {'int': 4531} |
| `chromeRendererMaxPssKb` | {'int': 4531} |
| `chromeRendererPssKb` | {'int': 4531} |
| `chromeRenderers` | {'int': 4531} |
| `chromeTabs` | {'int': 4531} |
| `chromeTabsProbedProfiles` | {'int': 4531} |
| `chromeUtilityPssKb` | {'int': 4531} |
| `desktopPssKb` | {'int': 4531} |
| `hostPssKb` | {'int': 4531} |
| `kind` | {'str': 4531} |
| `memAvailableKb` | {'int': 4531} |
| `memTotalKb` | {'int': 4531} |
| `otherPssKb` | {'int': 4531} |
| `processes` | {'int': 4531} |
| `pssFallbackProcesses` | {'int': 4531} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4531} |
| `boundedLogPssKb` | {'int': 4531} |
| `boxNodeOtherPssKb` | {'int': 4531} |
| `cookiePersistPssKb` | {'int': 4531} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4531} |
| `execDaemonWindowProcesses` | {'int': 4531} |
| `execDaemonWindowPssKb` | {'int': 4531} |
| `kind` | {'str': 4531} |
| `playwrightServerPssKb` | {'int': 4531} |
| `playwrightWorkerPssKb` | {'int': 4531} |
| `sandHostPssKb` | {'int': 4531} |
| `sessionSyncPssKb` | {'int': 4531} |
| `supervisorPssKb` | {'int': 4531} |
| `uaGovernorPssKb` | {'int': 4531} |
| `unrecognizedNodeProcesses` | {'int': 4531} |
| `unrecognizedNodePssKb` | {'int': 4531} |
| `webBotAuthPssKb` | {'int': 4531} |
| `windowRouterPssKb` | {'int': 4531} |
| `xfcePanelPssKb` | {'int': 4531} |
| `xvfbPssKb` | {'int': 4531} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4531 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
