# sandbox_telemetry_parse — 2026-12-17 17:56:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4986809 lines=10826
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4862 |
| `process_role_sample` | 4862 |
| `store_fuse_start` | 1092 |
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
| `chromeBrowserPssKb` | {'int': 4862} |
| `chromeGpuPssKb` | {'int': 4862} |
| `chromeOtherPssKb` | {'int': 4862} |
| `chromeProcesses` | {'int': 4862} |
| `chromeProfiles` | {'int': 4862} |
| `chromeRendererMaxPssKb` | {'int': 4862} |
| `chromeRendererPssKb` | {'int': 4862} |
| `chromeRenderers` | {'int': 4862} |
| `chromeTabs` | {'int': 4862} |
| `chromeTabsProbedProfiles` | {'int': 4862} |
| `chromeUtilityPssKb` | {'int': 4862} |
| `desktopPssKb` | {'int': 4862} |
| `hostPssKb` | {'int': 4862} |
| `kind` | {'str': 4862} |
| `memAvailableKb` | {'int': 4862} |
| `memTotalKb` | {'int': 4862} |
| `otherPssKb` | {'int': 4862} |
| `processes` | {'int': 4862} |
| `pssFallbackProcesses` | {'int': 4862} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4862} |
| `boundedLogPssKb` | {'int': 4862} |
| `boxNodeOtherPssKb` | {'int': 4862} |
| `cookiePersistPssKb` | {'int': 4862} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4862} |
| `execDaemonWindowProcesses` | {'int': 4862} |
| `execDaemonWindowPssKb` | {'int': 4862} |
| `kind` | {'str': 4862} |
| `playwrightServerPssKb` | {'int': 4862} |
| `playwrightWorkerPssKb` | {'int': 4862} |
| `sandHostPssKb` | {'int': 4862} |
| `sessionSyncPssKb` | {'int': 4862} |
| `supervisorPssKb` | {'int': 4862} |
| `uaGovernorPssKb` | {'int': 4862} |
| `unrecognizedNodeProcesses` | {'int': 4862} |
| `unrecognizedNodePssKb` | {'int': 4862} |
| `webBotAuthPssKb` | {'int': 4862} |
| `windowRouterPssKb` | {'int': 4862} |
| `xfcePanelPssKb` | {'int': 4862} |
| `xvfbPssKb` | {'int': 4862} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1092} |
| `kind` | {'str': 1092} |
| `source` | {'str': 1092} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4862 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
