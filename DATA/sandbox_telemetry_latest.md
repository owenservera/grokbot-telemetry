# sandbox_telemetry_parse — 2026-12-18 14:29:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5875223 lines=12745
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5730 |
| `process_role_sample` | 5730 |
| `store_fuse_start` | 1275 |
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
| `chromeBrowserPssKb` | {'int': 5730} |
| `chromeGpuPssKb` | {'int': 5730} |
| `chromeOtherPssKb` | {'int': 5730} |
| `chromeProcesses` | {'int': 5730} |
| `chromeProfiles` | {'int': 5730} |
| `chromeRendererMaxPssKb` | {'int': 5730} |
| `chromeRendererPssKb` | {'int': 5730} |
| `chromeRenderers` | {'int': 5730} |
| `chromeTabs` | {'int': 5730} |
| `chromeTabsProbedProfiles` | {'int': 5730} |
| `chromeUtilityPssKb` | {'int': 5730} |
| `desktopPssKb` | {'int': 5730} |
| `hostPssKb` | {'int': 5730} |
| `kind` | {'str': 5730} |
| `memAvailableKb` | {'int': 5730} |
| `memTotalKb` | {'int': 5730} |
| `otherPssKb` | {'int': 5730} |
| `processes` | {'int': 5730} |
| `pssFallbackProcesses` | {'int': 5730} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5730} |
| `boundedLogPssKb` | {'int': 5730} |
| `boxNodeOtherPssKb` | {'int': 5730} |
| `cookiePersistPssKb` | {'int': 5730} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5730} |
| `execDaemonWindowProcesses` | {'int': 5730} |
| `execDaemonWindowPssKb` | {'int': 5730} |
| `kind` | {'str': 5730} |
| `playwrightServerPssKb` | {'int': 5730} |
| `playwrightWorkerPssKb` | {'int': 5730} |
| `sandHostPssKb` | {'int': 5730} |
| `sessionSyncPssKb` | {'int': 5730} |
| `supervisorPssKb` | {'int': 5730} |
| `uaGovernorPssKb` | {'int': 5730} |
| `unrecognizedNodeProcesses` | {'int': 5730} |
| `unrecognizedNodePssKb` | {'int': 5730} |
| `webBotAuthPssKb` | {'int': 5730} |
| `windowRouterPssKb` | {'int': 5730} |
| `xfcePanelPssKb` | {'int': 5730} |
| `xvfbPssKb` | {'int': 5730} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1275} |
| `kind` | {'str': 1275} |
| `source` | {'str': 1275} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5730 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
