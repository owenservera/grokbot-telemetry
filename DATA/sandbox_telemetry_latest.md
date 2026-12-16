# sandbox_telemetry_parse — 2026-12-16 12:47:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3633406 lines=7938
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3542 |
| `process_role_sample` | 3542 |
| `store_fuse_start` | 844 |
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
| `chromeBrowserPssKb` | {'int': 3542} |
| `chromeGpuPssKb` | {'int': 3542} |
| `chromeOtherPssKb` | {'int': 3542} |
| `chromeProcesses` | {'int': 3542} |
| `chromeProfiles` | {'int': 3542} |
| `chromeRendererMaxPssKb` | {'int': 3542} |
| `chromeRendererPssKb` | {'int': 3542} |
| `chromeRenderers` | {'int': 3542} |
| `chromeTabs` | {'int': 3542} |
| `chromeTabsProbedProfiles` | {'int': 3542} |
| `chromeUtilityPssKb` | {'int': 3542} |
| `desktopPssKb` | {'int': 3542} |
| `hostPssKb` | {'int': 3542} |
| `kind` | {'str': 3542} |
| `memAvailableKb` | {'int': 3542} |
| `memTotalKb` | {'int': 3542} |
| `otherPssKb` | {'int': 3542} |
| `processes` | {'int': 3542} |
| `pssFallbackProcesses` | {'int': 3542} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3542} |
| `boundedLogPssKb` | {'int': 3542} |
| `boxNodeOtherPssKb` | {'int': 3542} |
| `cookiePersistPssKb` | {'int': 3542} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3542} |
| `execDaemonWindowProcesses` | {'int': 3542} |
| `execDaemonWindowPssKb` | {'int': 3542} |
| `kind` | {'str': 3542} |
| `playwrightServerPssKb` | {'int': 3542} |
| `playwrightWorkerPssKb` | {'int': 3542} |
| `sandHostPssKb` | {'int': 3542} |
| `sessionSyncPssKb` | {'int': 3542} |
| `supervisorPssKb` | {'int': 3542} |
| `uaGovernorPssKb` | {'int': 3542} |
| `unrecognizedNodeProcesses` | {'int': 3542} |
| `unrecognizedNodePssKb` | {'int': 3542} |
| `webBotAuthPssKb` | {'int': 3542} |
| `windowRouterPssKb` | {'int': 3542} |
| `xfcePanelPssKb` | {'int': 3542} |
| `xvfbPssKb` | {'int': 3542} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 844} |
| `kind` | {'str': 844} |
| `source` | {'str': 844} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3542 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
