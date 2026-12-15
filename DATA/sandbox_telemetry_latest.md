# sandbox_telemetry_parse — 2026-12-15 04:29:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2243738 lines=4929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2190 |
| `process_role_sample` | 2190 |
| `store_fuse_start` | 541 |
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
| `chromeBrowserPssKb` | {'int': 2190} |
| `chromeGpuPssKb` | {'int': 2190} |
| `chromeOtherPssKb` | {'int': 2190} |
| `chromeProcesses` | {'int': 2190} |
| `chromeProfiles` | {'int': 2190} |
| `chromeRendererMaxPssKb` | {'int': 2190} |
| `chromeRendererPssKb` | {'int': 2190} |
| `chromeRenderers` | {'int': 2190} |
| `chromeTabs` | {'int': 2190} |
| `chromeTabsProbedProfiles` | {'int': 2190} |
| `chromeUtilityPssKb` | {'int': 2190} |
| `desktopPssKb` | {'int': 2190} |
| `hostPssKb` | {'int': 2190} |
| `kind` | {'str': 2190} |
| `memAvailableKb` | {'int': 2190} |
| `memTotalKb` | {'int': 2190} |
| `otherPssKb` | {'int': 2190} |
| `processes` | {'int': 2190} |
| `pssFallbackProcesses` | {'int': 2190} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2190} |
| `boundedLogPssKb` | {'int': 2190} |
| `boxNodeOtherPssKb` | {'int': 2190} |
| `cookiePersistPssKb` | {'int': 2190} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2190} |
| `execDaemonWindowProcesses` | {'int': 2190} |
| `execDaemonWindowPssKb` | {'int': 2190} |
| `kind` | {'str': 2190} |
| `playwrightServerPssKb` | {'int': 2190} |
| `playwrightWorkerPssKb` | {'int': 2190} |
| `sandHostPssKb` | {'int': 2190} |
| `sessionSyncPssKb` | {'int': 2190} |
| `supervisorPssKb` | {'int': 2190} |
| `uaGovernorPssKb` | {'int': 2190} |
| `unrecognizedNodeProcesses` | {'int': 2190} |
| `unrecognizedNodePssKb` | {'int': 2190} |
| `webBotAuthPssKb` | {'int': 2190} |
| `windowRouterPssKb` | {'int': 2190} |
| `xfcePanelPssKb` | {'int': 2190} |
| `xvfbPssKb` | {'int': 2190} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 541} |
| `kind` | {'str': 541} |
| `source` | {'str': 541} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2190 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
