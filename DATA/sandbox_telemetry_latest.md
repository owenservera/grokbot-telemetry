# sandbox_telemetry_parse — 2026-12-16 12:58:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3642581 lines=7957
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3551 |
| `process_role_sample` | 3551 |
| `store_fuse_start` | 845 |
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
| `chromeBrowserPssKb` | {'int': 3551} |
| `chromeGpuPssKb` | {'int': 3551} |
| `chromeOtherPssKb` | {'int': 3551} |
| `chromeProcesses` | {'int': 3551} |
| `chromeProfiles` | {'int': 3551} |
| `chromeRendererMaxPssKb` | {'int': 3551} |
| `chromeRendererPssKb` | {'int': 3551} |
| `chromeRenderers` | {'int': 3551} |
| `chromeTabs` | {'int': 3551} |
| `chromeTabsProbedProfiles` | {'int': 3551} |
| `chromeUtilityPssKb` | {'int': 3551} |
| `desktopPssKb` | {'int': 3551} |
| `hostPssKb` | {'int': 3551} |
| `kind` | {'str': 3551} |
| `memAvailableKb` | {'int': 3551} |
| `memTotalKb` | {'int': 3551} |
| `otherPssKb` | {'int': 3551} |
| `processes` | {'int': 3551} |
| `pssFallbackProcesses` | {'int': 3551} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3551} |
| `boundedLogPssKb` | {'int': 3551} |
| `boxNodeOtherPssKb` | {'int': 3551} |
| `cookiePersistPssKb` | {'int': 3551} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3551} |
| `execDaemonWindowProcesses` | {'int': 3551} |
| `execDaemonWindowPssKb` | {'int': 3551} |
| `kind` | {'str': 3551} |
| `playwrightServerPssKb` | {'int': 3551} |
| `playwrightWorkerPssKb` | {'int': 3551} |
| `sandHostPssKb` | {'int': 3551} |
| `sessionSyncPssKb` | {'int': 3551} |
| `supervisorPssKb` | {'int': 3551} |
| `uaGovernorPssKb` | {'int': 3551} |
| `unrecognizedNodeProcesses` | {'int': 3551} |
| `unrecognizedNodePssKb` | {'int': 3551} |
| `webBotAuthPssKb` | {'int': 3551} |
| `windowRouterPssKb` | {'int': 3551} |
| `xfcePanelPssKb` | {'int': 3551} |
| `xvfbPssKb` | {'int': 3551} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 845} |
| `kind` | {'str': 845} |
| `source` | {'str': 845} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3551 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
