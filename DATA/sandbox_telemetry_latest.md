# sandbox_telemetry_parse — 2026-12-17 11:32:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4694058 lines=10195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4577 |
| `process_role_sample` | 4577 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4577} |
| `chromeGpuPssKb` | {'int': 4577} |
| `chromeOtherPssKb` | {'int': 4577} |
| `chromeProcesses` | {'int': 4577} |
| `chromeProfiles` | {'int': 4577} |
| `chromeRendererMaxPssKb` | {'int': 4577} |
| `chromeRendererPssKb` | {'int': 4577} |
| `chromeRenderers` | {'int': 4577} |
| `chromeTabs` | {'int': 4577} |
| `chromeTabsProbedProfiles` | {'int': 4577} |
| `chromeUtilityPssKb` | {'int': 4577} |
| `desktopPssKb` | {'int': 4577} |
| `hostPssKb` | {'int': 4577} |
| `kind` | {'str': 4577} |
| `memAvailableKb` | {'int': 4577} |
| `memTotalKb` | {'int': 4577} |
| `otherPssKb` | {'int': 4577} |
| `processes` | {'int': 4577} |
| `pssFallbackProcesses` | {'int': 4577} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4577} |
| `boundedLogPssKb` | {'int': 4577} |
| `boxNodeOtherPssKb` | {'int': 4577} |
| `cookiePersistPssKb` | {'int': 4577} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4577} |
| `execDaemonWindowProcesses` | {'int': 4577} |
| `execDaemonWindowPssKb` | {'int': 4577} |
| `kind` | {'str': 4577} |
| `playwrightServerPssKb` | {'int': 4577} |
| `playwrightWorkerPssKb` | {'int': 4577} |
| `sandHostPssKb` | {'int': 4577} |
| `sessionSyncPssKb` | {'int': 4577} |
| `supervisorPssKb` | {'int': 4577} |
| `uaGovernorPssKb` | {'int': 4577} |
| `unrecognizedNodeProcesses` | {'int': 4577} |
| `unrecognizedNodePssKb` | {'int': 4577} |
| `webBotAuthPssKb` | {'int': 4577} |
| `windowRouterPssKb` | {'int': 4577} |
| `xfcePanelPssKb` | {'int': 4577} |
| `xvfbPssKb` | {'int': 4577} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4577 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
