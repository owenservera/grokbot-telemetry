# sandbox_telemetry_parse — 2026-12-18 16:56:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5972555 lines=12959
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5825 |
| `process_role_sample` | 5825 |
| `store_fuse_start` | 1299 |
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
| `chromeBrowserPssKb` | {'int': 5825} |
| `chromeGpuPssKb` | {'int': 5825} |
| `chromeOtherPssKb` | {'int': 5825} |
| `chromeProcesses` | {'int': 5825} |
| `chromeProfiles` | {'int': 5825} |
| `chromeRendererMaxPssKb` | {'int': 5825} |
| `chromeRendererPssKb` | {'int': 5825} |
| `chromeRenderers` | {'int': 5825} |
| `chromeTabs` | {'int': 5825} |
| `chromeTabsProbedProfiles` | {'int': 5825} |
| `chromeUtilityPssKb` | {'int': 5825} |
| `desktopPssKb` | {'int': 5825} |
| `hostPssKb` | {'int': 5825} |
| `kind` | {'str': 5825} |
| `memAvailableKb` | {'int': 5825} |
| `memTotalKb` | {'int': 5825} |
| `otherPssKb` | {'int': 5825} |
| `processes` | {'int': 5825} |
| `pssFallbackProcesses` | {'int': 5825} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5825} |
| `boundedLogPssKb` | {'int': 5825} |
| `boxNodeOtherPssKb` | {'int': 5825} |
| `cookiePersistPssKb` | {'int': 5825} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5825} |
| `execDaemonWindowProcesses` | {'int': 5825} |
| `execDaemonWindowPssKb` | {'int': 5825} |
| `kind` | {'str': 5825} |
| `playwrightServerPssKb` | {'int': 5825} |
| `playwrightWorkerPssKb` | {'int': 5825} |
| `sandHostPssKb` | {'int': 5825} |
| `sessionSyncPssKb` | {'int': 5825} |
| `supervisorPssKb` | {'int': 5825} |
| `uaGovernorPssKb` | {'int': 5825} |
| `unrecognizedNodeProcesses` | {'int': 5825} |
| `unrecognizedNodePssKb` | {'int': 5825} |
| `webBotAuthPssKb` | {'int': 5825} |
| `windowRouterPssKb` | {'int': 5825} |
| `xfcePanelPssKb` | {'int': 5825} |
| `xvfbPssKb` | {'int': 5825} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1299} |
| `kind` | {'str': 1299} |
| `source` | {'str': 1299} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5825 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
