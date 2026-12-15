# sandbox_telemetry_parse — 2026-12-15 19:07:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2871308 lines=6298
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2800 |
| `process_role_sample` | 2800 |
| `store_fuse_start` | 688 |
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
| `chromeBrowserPssKb` | {'int': 2800} |
| `chromeGpuPssKb` | {'int': 2800} |
| `chromeOtherPssKb` | {'int': 2800} |
| `chromeProcesses` | {'int': 2800} |
| `chromeProfiles` | {'int': 2800} |
| `chromeRendererMaxPssKb` | {'int': 2800} |
| `chromeRendererPssKb` | {'int': 2800} |
| `chromeRenderers` | {'int': 2800} |
| `chromeTabs` | {'int': 2800} |
| `chromeTabsProbedProfiles` | {'int': 2800} |
| `chromeUtilityPssKb` | {'int': 2800} |
| `desktopPssKb` | {'int': 2800} |
| `hostPssKb` | {'int': 2800} |
| `kind` | {'str': 2800} |
| `memAvailableKb` | {'int': 2800} |
| `memTotalKb` | {'int': 2800} |
| `otherPssKb` | {'int': 2800} |
| `processes` | {'int': 2800} |
| `pssFallbackProcesses` | {'int': 2800} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2800} |
| `boundedLogPssKb` | {'int': 2800} |
| `boxNodeOtherPssKb` | {'int': 2800} |
| `cookiePersistPssKb` | {'int': 2800} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2800} |
| `execDaemonWindowProcesses` | {'int': 2800} |
| `execDaemonWindowPssKb` | {'int': 2800} |
| `kind` | {'str': 2800} |
| `playwrightServerPssKb` | {'int': 2800} |
| `playwrightWorkerPssKb` | {'int': 2800} |
| `sandHostPssKb` | {'int': 2800} |
| `sessionSyncPssKb` | {'int': 2800} |
| `supervisorPssKb` | {'int': 2800} |
| `uaGovernorPssKb` | {'int': 2800} |
| `unrecognizedNodeProcesses` | {'int': 2800} |
| `unrecognizedNodePssKb` | {'int': 2800} |
| `webBotAuthPssKb` | {'int': 2800} |
| `windowRouterPssKb` | {'int': 2800} |
| `xfcePanelPssKb` | {'int': 2800} |
| `xvfbPssKb` | {'int': 2800} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 688} |
| `kind` | {'str': 688} |
| `source` | {'str': 688} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2800 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
