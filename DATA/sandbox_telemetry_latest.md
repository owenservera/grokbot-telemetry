# sandbox_telemetry_parse — 2026-12-18 04:14:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5436886 lines=11797
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5301 |
| `process_role_sample` | 5301 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5301} |
| `chromeGpuPssKb` | {'int': 5301} |
| `chromeOtherPssKb` | {'int': 5301} |
| `chromeProcesses` | {'int': 5301} |
| `chromeProfiles` | {'int': 5301} |
| `chromeRendererMaxPssKb` | {'int': 5301} |
| `chromeRendererPssKb` | {'int': 5301} |
| `chromeRenderers` | {'int': 5301} |
| `chromeTabs` | {'int': 5301} |
| `chromeTabsProbedProfiles` | {'int': 5301} |
| `chromeUtilityPssKb` | {'int': 5301} |
| `desktopPssKb` | {'int': 5301} |
| `hostPssKb` | {'int': 5301} |
| `kind` | {'str': 5301} |
| `memAvailableKb` | {'int': 5301} |
| `memTotalKb` | {'int': 5301} |
| `otherPssKb` | {'int': 5301} |
| `processes` | {'int': 5301} |
| `pssFallbackProcesses` | {'int': 5301} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5301} |
| `boundedLogPssKb` | {'int': 5301} |
| `boxNodeOtherPssKb` | {'int': 5301} |
| `cookiePersistPssKb` | {'int': 5301} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5301} |
| `execDaemonWindowProcesses` | {'int': 5301} |
| `execDaemonWindowPssKb` | {'int': 5301} |
| `kind` | {'str': 5301} |
| `playwrightServerPssKb` | {'int': 5301} |
| `playwrightWorkerPssKb` | {'int': 5301} |
| `sandHostPssKb` | {'int': 5301} |
| `sessionSyncPssKb` | {'int': 5301} |
| `supervisorPssKb` | {'int': 5301} |
| `uaGovernorPssKb` | {'int': 5301} |
| `unrecognizedNodeProcesses` | {'int': 5301} |
| `unrecognizedNodePssKb` | {'int': 5301} |
| `webBotAuthPssKb` | {'int': 5301} |
| `windowRouterPssKb` | {'int': 5301} |
| `xfcePanelPssKb` | {'int': 5301} |
| `xvfbPssKb` | {'int': 5301} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5301 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
