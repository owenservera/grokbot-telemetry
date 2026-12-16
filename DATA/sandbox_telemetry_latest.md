# sandbox_telemetry_parse — 2026-12-17 00:34:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4184441 lines=9107
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4080 |
| `process_role_sample` | 4080 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4080} |
| `chromeGpuPssKb` | {'int': 4080} |
| `chromeOtherPssKb` | {'int': 4080} |
| `chromeProcesses` | {'int': 4080} |
| `chromeProfiles` | {'int': 4080} |
| `chromeRendererMaxPssKb` | {'int': 4080} |
| `chromeRendererPssKb` | {'int': 4080} |
| `chromeRenderers` | {'int': 4080} |
| `chromeTabs` | {'int': 4080} |
| `chromeTabsProbedProfiles` | {'int': 4080} |
| `chromeUtilityPssKb` | {'int': 4080} |
| `desktopPssKb` | {'int': 4080} |
| `hostPssKb` | {'int': 4080} |
| `kind` | {'str': 4080} |
| `memAvailableKb` | {'int': 4080} |
| `memTotalKb` | {'int': 4080} |
| `otherPssKb` | {'int': 4080} |
| `processes` | {'int': 4080} |
| `pssFallbackProcesses` | {'int': 4080} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4080} |
| `boundedLogPssKb` | {'int': 4080} |
| `boxNodeOtherPssKb` | {'int': 4080} |
| `cookiePersistPssKb` | {'int': 4080} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4080} |
| `execDaemonWindowProcesses` | {'int': 4080} |
| `execDaemonWindowPssKb` | {'int': 4080} |
| `kind` | {'str': 4080} |
| `playwrightServerPssKb` | {'int': 4080} |
| `playwrightWorkerPssKb` | {'int': 4080} |
| `sandHostPssKb` | {'int': 4080} |
| `sessionSyncPssKb` | {'int': 4080} |
| `supervisorPssKb` | {'int': 4080} |
| `uaGovernorPssKb` | {'int': 4080} |
| `unrecognizedNodeProcesses` | {'int': 4080} |
| `unrecognizedNodePssKb` | {'int': 4080} |
| `webBotAuthPssKb` | {'int': 4080} |
| `windowRouterPssKb` | {'int': 4080} |
| `xfcePanelPssKb` | {'int': 4080} |
| `xvfbPssKb` | {'int': 4080} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4080 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
