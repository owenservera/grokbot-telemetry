# sandbox_telemetry_parse — 2026-12-21 17:02:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6740414 lines=14621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6576 |
| `process_role_sample` | 6576 |
| `store_fuse_start` | 1457 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6576} |
| `chromeGpuPssKb` | {'int': 6576} |
| `chromeOtherPssKb` | {'int': 6576} |
| `chromeProcesses` | {'int': 6576} |
| `chromeProfiles` | {'int': 6576} |
| `chromeRendererMaxPssKb` | {'int': 6576} |
| `chromeRendererPssKb` | {'int': 6576} |
| `chromeRenderers` | {'int': 6576} |
| `chromeTabs` | {'int': 6576} |
| `chromeTabsProbedProfiles` | {'int': 6576} |
| `chromeUtilityPssKb` | {'int': 6576} |
| `desktopPssKb` | {'int': 6576} |
| `hostPssKb` | {'int': 6576} |
| `kind` | {'str': 6576} |
| `memAvailableKb` | {'int': 6576} |
| `memTotalKb` | {'int': 6576} |
| `otherPssKb` | {'int': 6576} |
| `processes` | {'int': 6576} |
| `pssFallbackProcesses` | {'int': 6576} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6576} |
| `boundedLogPssKb` | {'int': 6576} |
| `boxNodeOtherPssKb` | {'int': 6576} |
| `cookiePersistPssKb` | {'int': 6576} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6576} |
| `execDaemonWindowProcesses` | {'int': 6576} |
| `execDaemonWindowPssKb` | {'int': 6576} |
| `kind` | {'str': 6576} |
| `playwrightServerPssKb` | {'int': 6576} |
| `playwrightWorkerPssKb` | {'int': 6576} |
| `sandHostPssKb` | {'int': 6576} |
| `sessionSyncPssKb` | {'int': 6576} |
| `supervisorPssKb` | {'int': 6576} |
| `uaGovernorPssKb` | {'int': 6576} |
| `unrecognizedNodeProcesses` | {'int': 6576} |
| `unrecognizedNodePssKb` | {'int': 6576} |
| `webBotAuthPssKb` | {'int': 6576} |
| `windowRouterPssKb` | {'int': 6576} |
| `xfcePanelPssKb` | {'int': 6576} |
| `xvfbPssKb` | {'int': 6576} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1457} |
| `kind` | {'str': 1457} |
| `source` | {'str': 1457} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6576 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
