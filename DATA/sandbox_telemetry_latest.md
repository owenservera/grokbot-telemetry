# sandbox_telemetry_parse — 2026-12-17 09:26:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4598961 lines=9995
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4484 |
| `process_role_sample` | 4484 |
| `store_fuse_start` | 1017 |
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
| `chromeBrowserPssKb` | {'int': 4484} |
| `chromeGpuPssKb` | {'int': 4484} |
| `chromeOtherPssKb` | {'int': 4484} |
| `chromeProcesses` | {'int': 4484} |
| `chromeProfiles` | {'int': 4484} |
| `chromeRendererMaxPssKb` | {'int': 4484} |
| `chromeRendererPssKb` | {'int': 4484} |
| `chromeRenderers` | {'int': 4484} |
| `chromeTabs` | {'int': 4484} |
| `chromeTabsProbedProfiles` | {'int': 4484} |
| `chromeUtilityPssKb` | {'int': 4484} |
| `desktopPssKb` | {'int': 4484} |
| `hostPssKb` | {'int': 4484} |
| `kind` | {'str': 4484} |
| `memAvailableKb` | {'int': 4484} |
| `memTotalKb` | {'int': 4484} |
| `otherPssKb` | {'int': 4484} |
| `processes` | {'int': 4484} |
| `pssFallbackProcesses` | {'int': 4484} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4484} |
| `boundedLogPssKb` | {'int': 4484} |
| `boxNodeOtherPssKb` | {'int': 4484} |
| `cookiePersistPssKb` | {'int': 4484} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4484} |
| `execDaemonWindowProcesses` | {'int': 4484} |
| `execDaemonWindowPssKb` | {'int': 4484} |
| `kind` | {'str': 4484} |
| `playwrightServerPssKb` | {'int': 4484} |
| `playwrightWorkerPssKb` | {'int': 4484} |
| `sandHostPssKb` | {'int': 4484} |
| `sessionSyncPssKb` | {'int': 4484} |
| `supervisorPssKb` | {'int': 4484} |
| `uaGovernorPssKb` | {'int': 4484} |
| `unrecognizedNodeProcesses` | {'int': 4484} |
| `unrecognizedNodePssKb` | {'int': 4484} |
| `webBotAuthPssKb` | {'int': 4484} |
| `windowRouterPssKb` | {'int': 4484} |
| `xfcePanelPssKb` | {'int': 4484} |
| `xvfbPssKb` | {'int': 4484} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1017} |
| `kind` | {'str': 1017} |
| `source` | {'str': 1017} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4484 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
