# sandbox_telemetry_parse — 2026-12-15 07:34:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2380378 lines=5225
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2323 |
| `process_role_sample` | 2323 |
| `store_fuse_start` | 571 |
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
| `chromeBrowserPssKb` | {'int': 2323} |
| `chromeGpuPssKb` | {'int': 2323} |
| `chromeOtherPssKb` | {'int': 2323} |
| `chromeProcesses` | {'int': 2323} |
| `chromeProfiles` | {'int': 2323} |
| `chromeRendererMaxPssKb` | {'int': 2323} |
| `chromeRendererPssKb` | {'int': 2323} |
| `chromeRenderers` | {'int': 2323} |
| `chromeTabs` | {'int': 2323} |
| `chromeTabsProbedProfiles` | {'int': 2323} |
| `chromeUtilityPssKb` | {'int': 2323} |
| `desktopPssKb` | {'int': 2323} |
| `hostPssKb` | {'int': 2323} |
| `kind` | {'str': 2323} |
| `memAvailableKb` | {'int': 2323} |
| `memTotalKb` | {'int': 2323} |
| `otherPssKb` | {'int': 2323} |
| `processes` | {'int': 2323} |
| `pssFallbackProcesses` | {'int': 2323} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2323} |
| `boundedLogPssKb` | {'int': 2323} |
| `boxNodeOtherPssKb` | {'int': 2323} |
| `cookiePersistPssKb` | {'int': 2323} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2323} |
| `execDaemonWindowProcesses` | {'int': 2323} |
| `execDaemonWindowPssKb` | {'int': 2323} |
| `kind` | {'str': 2323} |
| `playwrightServerPssKb` | {'int': 2323} |
| `playwrightWorkerPssKb` | {'int': 2323} |
| `sandHostPssKb` | {'int': 2323} |
| `sessionSyncPssKb` | {'int': 2323} |
| `supervisorPssKb` | {'int': 2323} |
| `uaGovernorPssKb` | {'int': 2323} |
| `unrecognizedNodeProcesses` | {'int': 2323} |
| `unrecognizedNodePssKb` | {'int': 2323} |
| `webBotAuthPssKb` | {'int': 2323} |
| `windowRouterPssKb` | {'int': 2323} |
| `xfcePanelPssKb` | {'int': 2323} |
| `xvfbPssKb` | {'int': 2323} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 571} |
| `kind` | {'str': 571} |
| `source` | {'str': 571} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2323 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
