# sandbox_telemetry_parse — 2026-12-15 08:01:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2395904 lines=5260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2338 |
| `process_role_sample` | 2338 |
| `store_fuse_start` | 576 |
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
| `chromeBrowserPssKb` | {'int': 2338} |
| `chromeGpuPssKb` | {'int': 2338} |
| `chromeOtherPssKb` | {'int': 2338} |
| `chromeProcesses` | {'int': 2338} |
| `chromeProfiles` | {'int': 2338} |
| `chromeRendererMaxPssKb` | {'int': 2338} |
| `chromeRendererPssKb` | {'int': 2338} |
| `chromeRenderers` | {'int': 2338} |
| `chromeTabs` | {'int': 2338} |
| `chromeTabsProbedProfiles` | {'int': 2338} |
| `chromeUtilityPssKb` | {'int': 2338} |
| `desktopPssKb` | {'int': 2338} |
| `hostPssKb` | {'int': 2338} |
| `kind` | {'str': 2338} |
| `memAvailableKb` | {'int': 2338} |
| `memTotalKb` | {'int': 2338} |
| `otherPssKb` | {'int': 2338} |
| `processes` | {'int': 2338} |
| `pssFallbackProcesses` | {'int': 2338} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2338} |
| `boundedLogPssKb` | {'int': 2338} |
| `boxNodeOtherPssKb` | {'int': 2338} |
| `cookiePersistPssKb` | {'int': 2338} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2338} |
| `execDaemonWindowProcesses` | {'int': 2338} |
| `execDaemonWindowPssKb` | {'int': 2338} |
| `kind` | {'str': 2338} |
| `playwrightServerPssKb` | {'int': 2338} |
| `playwrightWorkerPssKb` | {'int': 2338} |
| `sandHostPssKb` | {'int': 2338} |
| `sessionSyncPssKb` | {'int': 2338} |
| `supervisorPssKb` | {'int': 2338} |
| `uaGovernorPssKb` | {'int': 2338} |
| `unrecognizedNodeProcesses` | {'int': 2338} |
| `unrecognizedNodePssKb` | {'int': 2338} |
| `webBotAuthPssKb` | {'int': 2338} |
| `windowRouterPssKb` | {'int': 2338} |
| `xfcePanelPssKb` | {'int': 2338} |
| `xvfbPssKb` | {'int': 2338} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 576} |
| `kind` | {'str': 576} |
| `source` | {'str': 576} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2338 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
