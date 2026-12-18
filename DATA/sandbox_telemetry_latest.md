# sandbox_telemetry_parse — 2026-12-18 04:37:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5460024 lines=11843
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5324 |
| `process_role_sample` | 5324 |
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
| `chromeBrowserPssKb` | {'int': 5324} |
| `chromeGpuPssKb` | {'int': 5324} |
| `chromeOtherPssKb` | {'int': 5324} |
| `chromeProcesses` | {'int': 5324} |
| `chromeProfiles` | {'int': 5324} |
| `chromeRendererMaxPssKb` | {'int': 5324} |
| `chromeRendererPssKb` | {'int': 5324} |
| `chromeRenderers` | {'int': 5324} |
| `chromeTabs` | {'int': 5324} |
| `chromeTabsProbedProfiles` | {'int': 5324} |
| `chromeUtilityPssKb` | {'int': 5324} |
| `desktopPssKb` | {'int': 5324} |
| `hostPssKb` | {'int': 5324} |
| `kind` | {'str': 5324} |
| `memAvailableKb` | {'int': 5324} |
| `memTotalKb` | {'int': 5324} |
| `otherPssKb` | {'int': 5324} |
| `processes` | {'int': 5324} |
| `pssFallbackProcesses` | {'int': 5324} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5324} |
| `boundedLogPssKb` | {'int': 5324} |
| `boxNodeOtherPssKb` | {'int': 5324} |
| `cookiePersistPssKb` | {'int': 5324} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5324} |
| `execDaemonWindowProcesses` | {'int': 5324} |
| `execDaemonWindowPssKb` | {'int': 5324} |
| `kind` | {'str': 5324} |
| `playwrightServerPssKb` | {'int': 5324} |
| `playwrightWorkerPssKb` | {'int': 5324} |
| `sandHostPssKb` | {'int': 5324} |
| `sessionSyncPssKb` | {'int': 5324} |
| `supervisorPssKb` | {'int': 5324} |
| `uaGovernorPssKb` | {'int': 5324} |
| `unrecognizedNodeProcesses` | {'int': 5324} |
| `unrecognizedNodePssKb` | {'int': 5324} |
| `webBotAuthPssKb` | {'int': 5324} |
| `windowRouterPssKb` | {'int': 5324} |
| `xfcePanelPssKb` | {'int': 5324} |
| `xvfbPssKb` | {'int': 5324} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5324 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
