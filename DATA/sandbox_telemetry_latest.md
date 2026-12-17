# sandbox_telemetry_parse — 2026-12-17 15:38:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4880188 lines=10599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4758 |
| `process_role_sample` | 4758 |
| `store_fuse_start` | 1073 |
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
| `chromeBrowserPssKb` | {'int': 4758} |
| `chromeGpuPssKb` | {'int': 4758} |
| `chromeOtherPssKb` | {'int': 4758} |
| `chromeProcesses` | {'int': 4758} |
| `chromeProfiles` | {'int': 4758} |
| `chromeRendererMaxPssKb` | {'int': 4758} |
| `chromeRendererPssKb` | {'int': 4758} |
| `chromeRenderers` | {'int': 4758} |
| `chromeTabs` | {'int': 4758} |
| `chromeTabsProbedProfiles` | {'int': 4758} |
| `chromeUtilityPssKb` | {'int': 4758} |
| `desktopPssKb` | {'int': 4758} |
| `hostPssKb` | {'int': 4758} |
| `kind` | {'str': 4758} |
| `memAvailableKb` | {'int': 4758} |
| `memTotalKb` | {'int': 4758} |
| `otherPssKb` | {'int': 4758} |
| `processes` | {'int': 4758} |
| `pssFallbackProcesses` | {'int': 4758} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4758} |
| `boundedLogPssKb` | {'int': 4758} |
| `boxNodeOtherPssKb` | {'int': 4758} |
| `cookiePersistPssKb` | {'int': 4758} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4758} |
| `execDaemonWindowProcesses` | {'int': 4758} |
| `execDaemonWindowPssKb` | {'int': 4758} |
| `kind` | {'str': 4758} |
| `playwrightServerPssKb` | {'int': 4758} |
| `playwrightWorkerPssKb` | {'int': 4758} |
| `sandHostPssKb` | {'int': 4758} |
| `sessionSyncPssKb` | {'int': 4758} |
| `supervisorPssKb` | {'int': 4758} |
| `uaGovernorPssKb` | {'int': 4758} |
| `unrecognizedNodeProcesses` | {'int': 4758} |
| `unrecognizedNodePssKb` | {'int': 4758} |
| `webBotAuthPssKb` | {'int': 4758} |
| `windowRouterPssKb` | {'int': 4758} |
| `xfcePanelPssKb` | {'int': 4758} |
| `xvfbPssKb` | {'int': 4758} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1073} |
| `kind` | {'str': 1073} |
| `source` | {'str': 1073} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4758 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
