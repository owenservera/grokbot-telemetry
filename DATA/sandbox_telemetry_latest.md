# sandbox_telemetry_parse — 2026-12-17 09:10:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4586677 lines=9969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4472 |
| `process_role_sample` | 4472 |
| `store_fuse_start` | 1015 |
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
| `chromeBrowserPssKb` | {'int': 4472} |
| `chromeGpuPssKb` | {'int': 4472} |
| `chromeOtherPssKb` | {'int': 4472} |
| `chromeProcesses` | {'int': 4472} |
| `chromeProfiles` | {'int': 4472} |
| `chromeRendererMaxPssKb` | {'int': 4472} |
| `chromeRendererPssKb` | {'int': 4472} |
| `chromeRenderers` | {'int': 4472} |
| `chromeTabs` | {'int': 4472} |
| `chromeTabsProbedProfiles` | {'int': 4472} |
| `chromeUtilityPssKb` | {'int': 4472} |
| `desktopPssKb` | {'int': 4472} |
| `hostPssKb` | {'int': 4472} |
| `kind` | {'str': 4472} |
| `memAvailableKb` | {'int': 4472} |
| `memTotalKb` | {'int': 4472} |
| `otherPssKb` | {'int': 4472} |
| `processes` | {'int': 4472} |
| `pssFallbackProcesses` | {'int': 4472} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4472} |
| `boundedLogPssKb` | {'int': 4472} |
| `boxNodeOtherPssKb` | {'int': 4472} |
| `cookiePersistPssKb` | {'int': 4472} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4472} |
| `execDaemonWindowProcesses` | {'int': 4472} |
| `execDaemonWindowPssKb` | {'int': 4472} |
| `kind` | {'str': 4472} |
| `playwrightServerPssKb` | {'int': 4472} |
| `playwrightWorkerPssKb` | {'int': 4472} |
| `sandHostPssKb` | {'int': 4472} |
| `sessionSyncPssKb` | {'int': 4472} |
| `supervisorPssKb` | {'int': 4472} |
| `uaGovernorPssKb` | {'int': 4472} |
| `unrecognizedNodeProcesses` | {'int': 4472} |
| `unrecognizedNodePssKb` | {'int': 4472} |
| `webBotAuthPssKb` | {'int': 4472} |
| `windowRouterPssKb` | {'int': 4472} |
| `xfcePanelPssKb` | {'int': 4472} |
| `xvfbPssKb` | {'int': 4472} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1015} |
| `kind` | {'str': 1015} |
| `source` | {'str': 1015} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4472 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
