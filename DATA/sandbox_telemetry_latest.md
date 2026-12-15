# sandbox_telemetry_parse — 2026-12-15 18:22:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2838414 lines=6227
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2768 |
| `process_role_sample` | 2768 |
| `store_fuse_start` | 681 |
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
| `chromeBrowserPssKb` | {'int': 2768} |
| `chromeGpuPssKb` | {'int': 2768} |
| `chromeOtherPssKb` | {'int': 2768} |
| `chromeProcesses` | {'int': 2768} |
| `chromeProfiles` | {'int': 2768} |
| `chromeRendererMaxPssKb` | {'int': 2768} |
| `chromeRendererPssKb` | {'int': 2768} |
| `chromeRenderers` | {'int': 2768} |
| `chromeTabs` | {'int': 2768} |
| `chromeTabsProbedProfiles` | {'int': 2768} |
| `chromeUtilityPssKb` | {'int': 2768} |
| `desktopPssKb` | {'int': 2768} |
| `hostPssKb` | {'int': 2768} |
| `kind` | {'str': 2768} |
| `memAvailableKb` | {'int': 2768} |
| `memTotalKb` | {'int': 2768} |
| `otherPssKb` | {'int': 2768} |
| `processes` | {'int': 2768} |
| `pssFallbackProcesses` | {'int': 2768} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2768} |
| `boundedLogPssKb` | {'int': 2768} |
| `boxNodeOtherPssKb` | {'int': 2768} |
| `cookiePersistPssKb` | {'int': 2768} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2768} |
| `execDaemonWindowProcesses` | {'int': 2768} |
| `execDaemonWindowPssKb` | {'int': 2768} |
| `kind` | {'str': 2768} |
| `playwrightServerPssKb` | {'int': 2768} |
| `playwrightWorkerPssKb` | {'int': 2768} |
| `sandHostPssKb` | {'int': 2768} |
| `sessionSyncPssKb` | {'int': 2768} |
| `supervisorPssKb` | {'int': 2768} |
| `uaGovernorPssKb` | {'int': 2768} |
| `unrecognizedNodeProcesses` | {'int': 2768} |
| `unrecognizedNodePssKb` | {'int': 2768} |
| `webBotAuthPssKb` | {'int': 2768} |
| `windowRouterPssKb` | {'int': 2768} |
| `xfcePanelPssKb` | {'int': 2768} |
| `xvfbPssKb` | {'int': 2768} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 681} |
| `kind` | {'str': 681} |
| `source` | {'str': 681} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2768 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
