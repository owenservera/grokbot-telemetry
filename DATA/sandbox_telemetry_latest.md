# sandbox_telemetry_parse — 2026-12-18 06:26:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5536807 lines=12011
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5399 |
| `process_role_sample` | 5399 |
| `store_fuse_start` | 1203 |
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
| `chromeBrowserPssKb` | {'int': 5399} |
| `chromeGpuPssKb` | {'int': 5399} |
| `chromeOtherPssKb` | {'int': 5399} |
| `chromeProcesses` | {'int': 5399} |
| `chromeProfiles` | {'int': 5399} |
| `chromeRendererMaxPssKb` | {'int': 5399} |
| `chromeRendererPssKb` | {'int': 5399} |
| `chromeRenderers` | {'int': 5399} |
| `chromeTabs` | {'int': 5399} |
| `chromeTabsProbedProfiles` | {'int': 5399} |
| `chromeUtilityPssKb` | {'int': 5399} |
| `desktopPssKb` | {'int': 5399} |
| `hostPssKb` | {'int': 5399} |
| `kind` | {'str': 5399} |
| `memAvailableKb` | {'int': 5399} |
| `memTotalKb` | {'int': 5399} |
| `otherPssKb` | {'int': 5399} |
| `processes` | {'int': 5399} |
| `pssFallbackProcesses` | {'int': 5399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5399} |
| `boundedLogPssKb` | {'int': 5399} |
| `boxNodeOtherPssKb` | {'int': 5399} |
| `cookiePersistPssKb` | {'int': 5399} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5399} |
| `execDaemonWindowProcesses` | {'int': 5399} |
| `execDaemonWindowPssKb` | {'int': 5399} |
| `kind` | {'str': 5399} |
| `playwrightServerPssKb` | {'int': 5399} |
| `playwrightWorkerPssKb` | {'int': 5399} |
| `sandHostPssKb` | {'int': 5399} |
| `sessionSyncPssKb` | {'int': 5399} |
| `supervisorPssKb` | {'int': 5399} |
| `uaGovernorPssKb` | {'int': 5399} |
| `unrecognizedNodeProcesses` | {'int': 5399} |
| `unrecognizedNodePssKb` | {'int': 5399} |
| `webBotAuthPssKb` | {'int': 5399} |
| `windowRouterPssKb` | {'int': 5399} |
| `xfcePanelPssKb` | {'int': 5399} |
| `xvfbPssKb` | {'int': 5399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1203} |
| `kind` | {'str': 1203} |
| `source` | {'str': 1203} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
