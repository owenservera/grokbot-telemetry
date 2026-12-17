# sandbox_telemetry_parse — 2026-12-17 05:31:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4404438 lines=9583
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4294 |
| `process_role_sample` | 4294 |
| `store_fuse_start` | 985 |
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
| `chromeBrowserPssKb` | {'int': 4294} |
| `chromeGpuPssKb` | {'int': 4294} |
| `chromeOtherPssKb` | {'int': 4294} |
| `chromeProcesses` | {'int': 4294} |
| `chromeProfiles` | {'int': 4294} |
| `chromeRendererMaxPssKb` | {'int': 4294} |
| `chromeRendererPssKb` | {'int': 4294} |
| `chromeRenderers` | {'int': 4294} |
| `chromeTabs` | {'int': 4294} |
| `chromeTabsProbedProfiles` | {'int': 4294} |
| `chromeUtilityPssKb` | {'int': 4294} |
| `desktopPssKb` | {'int': 4294} |
| `hostPssKb` | {'int': 4294} |
| `kind` | {'str': 4294} |
| `memAvailableKb` | {'int': 4294} |
| `memTotalKb` | {'int': 4294} |
| `otherPssKb` | {'int': 4294} |
| `processes` | {'int': 4294} |
| `pssFallbackProcesses` | {'int': 4294} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4294} |
| `boundedLogPssKb` | {'int': 4294} |
| `boxNodeOtherPssKb` | {'int': 4294} |
| `cookiePersistPssKb` | {'int': 4294} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4294} |
| `execDaemonWindowProcesses` | {'int': 4294} |
| `execDaemonWindowPssKb` | {'int': 4294} |
| `kind` | {'str': 4294} |
| `playwrightServerPssKb` | {'int': 4294} |
| `playwrightWorkerPssKb` | {'int': 4294} |
| `sandHostPssKb` | {'int': 4294} |
| `sessionSyncPssKb` | {'int': 4294} |
| `supervisorPssKb` | {'int': 4294} |
| `uaGovernorPssKb` | {'int': 4294} |
| `unrecognizedNodeProcesses` | {'int': 4294} |
| `unrecognizedNodePssKb` | {'int': 4294} |
| `webBotAuthPssKb` | {'int': 4294} |
| `windowRouterPssKb` | {'int': 4294} |
| `xfcePanelPssKb` | {'int': 4294} |
| `xvfbPssKb` | {'int': 4294} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 985} |
| `kind` | {'str': 985} |
| `source` | {'str': 985} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4294 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
