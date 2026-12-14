# sandbox_telemetry_parse — 2026-12-14 16:04:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1716899 lines=3789
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1677 |
| `process_role_sample` | 1677 |
| `store_fuse_start` | 427 |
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
| `chromeBrowserPssKb` | {'int': 1677} |
| `chromeGpuPssKb` | {'int': 1677} |
| `chromeOtherPssKb` | {'int': 1677} |
| `chromeProcesses` | {'int': 1677} |
| `chromeProfiles` | {'int': 1677} |
| `chromeRendererMaxPssKb` | {'int': 1677} |
| `chromeRendererPssKb` | {'int': 1677} |
| `chromeRenderers` | {'int': 1677} |
| `chromeTabs` | {'int': 1677} |
| `chromeTabsProbedProfiles` | {'int': 1677} |
| `chromeUtilityPssKb` | {'int': 1677} |
| `desktopPssKb` | {'int': 1677} |
| `hostPssKb` | {'int': 1677} |
| `kind` | {'str': 1677} |
| `memAvailableKb` | {'int': 1677} |
| `memTotalKb` | {'int': 1677} |
| `otherPssKb` | {'int': 1677} |
| `processes` | {'int': 1677} |
| `pssFallbackProcesses` | {'int': 1677} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1677} |
| `boundedLogPssKb` | {'int': 1677} |
| `boxNodeOtherPssKb` | {'int': 1677} |
| `cookiePersistPssKb` | {'int': 1677} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1677} |
| `execDaemonWindowProcesses` | {'int': 1677} |
| `execDaemonWindowPssKb` | {'int': 1677} |
| `kind` | {'str': 1677} |
| `playwrightServerPssKb` | {'int': 1677} |
| `playwrightWorkerPssKb` | {'int': 1677} |
| `sandHostPssKb` | {'int': 1677} |
| `sessionSyncPssKb` | {'int': 1677} |
| `supervisorPssKb` | {'int': 1677} |
| `uaGovernorPssKb` | {'int': 1677} |
| `unrecognizedNodeProcesses` | {'int': 1677} |
| `unrecognizedNodePssKb` | {'int': 1677} |
| `webBotAuthPssKb` | {'int': 1677} |
| `windowRouterPssKb` | {'int': 1677} |
| `xfcePanelPssKb` | {'int': 1677} |
| `xvfbPssKb` | {'int': 1677} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 427} |
| `kind` | {'str': 427} |
| `source` | {'str': 427} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1677 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
