# sandbox_telemetry_parse — 2026-12-18 01:29:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5314391 lines=11533
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5181 |
| `process_role_sample` | 5181 |
| `store_fuse_start` | 1161 |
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
| `chromeBrowserPssKb` | {'int': 5181} |
| `chromeGpuPssKb` | {'int': 5181} |
| `chromeOtherPssKb` | {'int': 5181} |
| `chromeProcesses` | {'int': 5181} |
| `chromeProfiles` | {'int': 5181} |
| `chromeRendererMaxPssKb` | {'int': 5181} |
| `chromeRendererPssKb` | {'int': 5181} |
| `chromeRenderers` | {'int': 5181} |
| `chromeTabs` | {'int': 5181} |
| `chromeTabsProbedProfiles` | {'int': 5181} |
| `chromeUtilityPssKb` | {'int': 5181} |
| `desktopPssKb` | {'int': 5181} |
| `hostPssKb` | {'int': 5181} |
| `kind` | {'str': 5181} |
| `memAvailableKb` | {'int': 5181} |
| `memTotalKb` | {'int': 5181} |
| `otherPssKb` | {'int': 5181} |
| `processes` | {'int': 5181} |
| `pssFallbackProcesses` | {'int': 5181} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5181} |
| `boundedLogPssKb` | {'int': 5181} |
| `boxNodeOtherPssKb` | {'int': 5181} |
| `cookiePersistPssKb` | {'int': 5181} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5181} |
| `execDaemonWindowProcesses` | {'int': 5181} |
| `execDaemonWindowPssKb` | {'int': 5181} |
| `kind` | {'str': 5181} |
| `playwrightServerPssKb` | {'int': 5181} |
| `playwrightWorkerPssKb` | {'int': 5181} |
| `sandHostPssKb` | {'int': 5181} |
| `sessionSyncPssKb` | {'int': 5181} |
| `supervisorPssKb` | {'int': 5181} |
| `uaGovernorPssKb` | {'int': 5181} |
| `unrecognizedNodeProcesses` | {'int': 5181} |
| `unrecognizedNodePssKb` | {'int': 5181} |
| `webBotAuthPssKb` | {'int': 5181} |
| `windowRouterPssKb` | {'int': 5181} |
| `xfcePanelPssKb` | {'int': 5181} |
| `xvfbPssKb` | {'int': 5181} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1161} |
| `kind` | {'str': 1161} |
| `source` | {'str': 1161} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5181 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
