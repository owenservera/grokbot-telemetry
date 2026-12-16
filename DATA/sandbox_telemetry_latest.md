# sandbox_telemetry_parse — 2026-12-17 00:18:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4169195 lines=9076
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4065 |
| `process_role_sample` | 4065 |
| `store_fuse_start` | 936 |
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
| `chromeBrowserPssKb` | {'int': 4065} |
| `chromeGpuPssKb` | {'int': 4065} |
| `chromeOtherPssKb` | {'int': 4065} |
| `chromeProcesses` | {'int': 4065} |
| `chromeProfiles` | {'int': 4065} |
| `chromeRendererMaxPssKb` | {'int': 4065} |
| `chromeRendererPssKb` | {'int': 4065} |
| `chromeRenderers` | {'int': 4065} |
| `chromeTabs` | {'int': 4065} |
| `chromeTabsProbedProfiles` | {'int': 4065} |
| `chromeUtilityPssKb` | {'int': 4065} |
| `desktopPssKb` | {'int': 4065} |
| `hostPssKb` | {'int': 4065} |
| `kind` | {'str': 4065} |
| `memAvailableKb` | {'int': 4065} |
| `memTotalKb` | {'int': 4065} |
| `otherPssKb` | {'int': 4065} |
| `processes` | {'int': 4065} |
| `pssFallbackProcesses` | {'int': 4065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4065} |
| `boundedLogPssKb` | {'int': 4065} |
| `boxNodeOtherPssKb` | {'int': 4065} |
| `cookiePersistPssKb` | {'int': 4065} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4065} |
| `execDaemonWindowProcesses` | {'int': 4065} |
| `execDaemonWindowPssKb` | {'int': 4065} |
| `kind` | {'str': 4065} |
| `playwrightServerPssKb` | {'int': 4065} |
| `playwrightWorkerPssKb` | {'int': 4065} |
| `sandHostPssKb` | {'int': 4065} |
| `sessionSyncPssKb` | {'int': 4065} |
| `supervisorPssKb` | {'int': 4065} |
| `uaGovernorPssKb` | {'int': 4065} |
| `unrecognizedNodeProcesses` | {'int': 4065} |
| `unrecognizedNodePssKb` | {'int': 4065} |
| `webBotAuthPssKb` | {'int': 4065} |
| `windowRouterPssKb` | {'int': 4065} |
| `xfcePanelPssKb` | {'int': 4065} |
| `xvfbPssKb` | {'int': 4065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 936} |
| `kind` | {'str': 936} |
| `source` | {'str': 936} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
