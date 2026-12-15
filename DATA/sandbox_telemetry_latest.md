# sandbox_telemetry_parse — 2026-12-15 05:22:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2284767 lines=5017
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2230 |
| `process_role_sample` | 2230 |
| `store_fuse_start` | 549 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2230} |
| `chromeGpuPssKb` | {'int': 2230} |
| `chromeOtherPssKb` | {'int': 2230} |
| `chromeProcesses` | {'int': 2230} |
| `chromeProfiles` | {'int': 2230} |
| `chromeRendererMaxPssKb` | {'int': 2230} |
| `chromeRendererPssKb` | {'int': 2230} |
| `chromeRenderers` | {'int': 2230} |
| `chromeTabs` | {'int': 2230} |
| `chromeTabsProbedProfiles` | {'int': 2230} |
| `chromeUtilityPssKb` | {'int': 2230} |
| `desktopPssKb` | {'int': 2230} |
| `hostPssKb` | {'int': 2230} |
| `kind` | {'str': 2230} |
| `memAvailableKb` | {'int': 2230} |
| `memTotalKb` | {'int': 2230} |
| `otherPssKb` | {'int': 2230} |
| `processes` | {'int': 2230} |
| `pssFallbackProcesses` | {'int': 2230} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2230} |
| `boundedLogPssKb` | {'int': 2230} |
| `boxNodeOtherPssKb` | {'int': 2230} |
| `cookiePersistPssKb` | {'int': 2230} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2230} |
| `execDaemonWindowProcesses` | {'int': 2230} |
| `execDaemonWindowPssKb` | {'int': 2230} |
| `kind` | {'str': 2230} |
| `playwrightServerPssKb` | {'int': 2230} |
| `playwrightWorkerPssKb` | {'int': 2230} |
| `sandHostPssKb` | {'int': 2230} |
| `sessionSyncPssKb` | {'int': 2230} |
| `supervisorPssKb` | {'int': 2230} |
| `uaGovernorPssKb` | {'int': 2230} |
| `unrecognizedNodeProcesses` | {'int': 2230} |
| `unrecognizedNodePssKb` | {'int': 2230} |
| `webBotAuthPssKb` | {'int': 2230} |
| `windowRouterPssKb` | {'int': 2230} |
| `xfcePanelPssKb` | {'int': 2230} |
| `xvfbPssKb` | {'int': 2230} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 549} |
| `kind` | {'str': 549} |
| `source` | {'str': 549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2230 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
