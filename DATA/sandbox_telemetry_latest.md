# sandbox_telemetry_parse — 2026-12-17 14:31:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4833797 lines=10497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4713 |
| `process_role_sample` | 4713 |
| `store_fuse_start` | 1061 |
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
| `chromeBrowserPssKb` | {'int': 4713} |
| `chromeGpuPssKb` | {'int': 4713} |
| `chromeOtherPssKb` | {'int': 4713} |
| `chromeProcesses` | {'int': 4713} |
| `chromeProfiles` | {'int': 4713} |
| `chromeRendererMaxPssKb` | {'int': 4713} |
| `chromeRendererPssKb` | {'int': 4713} |
| `chromeRenderers` | {'int': 4713} |
| `chromeTabs` | {'int': 4713} |
| `chromeTabsProbedProfiles` | {'int': 4713} |
| `chromeUtilityPssKb` | {'int': 4713} |
| `desktopPssKb` | {'int': 4713} |
| `hostPssKb` | {'int': 4713} |
| `kind` | {'str': 4713} |
| `memAvailableKb` | {'int': 4713} |
| `memTotalKb` | {'int': 4713} |
| `otherPssKb` | {'int': 4713} |
| `processes` | {'int': 4713} |
| `pssFallbackProcesses` | {'int': 4713} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4713} |
| `boundedLogPssKb` | {'int': 4713} |
| `boxNodeOtherPssKb` | {'int': 4713} |
| `cookiePersistPssKb` | {'int': 4713} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4713} |
| `execDaemonWindowProcesses` | {'int': 4713} |
| `execDaemonWindowPssKb` | {'int': 4713} |
| `kind` | {'str': 4713} |
| `playwrightServerPssKb` | {'int': 4713} |
| `playwrightWorkerPssKb` | {'int': 4713} |
| `sandHostPssKb` | {'int': 4713} |
| `sessionSyncPssKb` | {'int': 4713} |
| `supervisorPssKb` | {'int': 4713} |
| `uaGovernorPssKb` | {'int': 4713} |
| `unrecognizedNodeProcesses` | {'int': 4713} |
| `unrecognizedNodePssKb` | {'int': 4713} |
| `webBotAuthPssKb` | {'int': 4713} |
| `windowRouterPssKb` | {'int': 4713} |
| `xfcePanelPssKb` | {'int': 4713} |
| `xvfbPssKb` | {'int': 4713} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1061} |
| `kind` | {'str': 1061} |
| `source` | {'str': 1061} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4713 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
