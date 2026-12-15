# sandbox_telemetry_parse — 2026-12-15 13:05:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2613096 lines=5736
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2549 |
| `process_role_sample` | 2549 |
| `store_fuse_start` | 630 |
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
| `chromeBrowserPssKb` | {'int': 2549} |
| `chromeGpuPssKb` | {'int': 2549} |
| `chromeOtherPssKb` | {'int': 2549} |
| `chromeProcesses` | {'int': 2549} |
| `chromeProfiles` | {'int': 2549} |
| `chromeRendererMaxPssKb` | {'int': 2549} |
| `chromeRendererPssKb` | {'int': 2549} |
| `chromeRenderers` | {'int': 2549} |
| `chromeTabs` | {'int': 2549} |
| `chromeTabsProbedProfiles` | {'int': 2549} |
| `chromeUtilityPssKb` | {'int': 2549} |
| `desktopPssKb` | {'int': 2549} |
| `hostPssKb` | {'int': 2549} |
| `kind` | {'str': 2549} |
| `memAvailableKb` | {'int': 2549} |
| `memTotalKb` | {'int': 2549} |
| `otherPssKb` | {'int': 2549} |
| `processes` | {'int': 2549} |
| `pssFallbackProcesses` | {'int': 2549} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2549} |
| `boundedLogPssKb` | {'int': 2549} |
| `boxNodeOtherPssKb` | {'int': 2549} |
| `cookiePersistPssKb` | {'int': 2549} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2549} |
| `execDaemonWindowProcesses` | {'int': 2549} |
| `execDaemonWindowPssKb` | {'int': 2549} |
| `kind` | {'str': 2549} |
| `playwrightServerPssKb` | {'int': 2549} |
| `playwrightWorkerPssKb` | {'int': 2549} |
| `sandHostPssKb` | {'int': 2549} |
| `sessionSyncPssKb` | {'int': 2549} |
| `supervisorPssKb` | {'int': 2549} |
| `uaGovernorPssKb` | {'int': 2549} |
| `unrecognizedNodeProcesses` | {'int': 2549} |
| `unrecognizedNodePssKb` | {'int': 2549} |
| `webBotAuthPssKb` | {'int': 2549} |
| `windowRouterPssKb` | {'int': 2549} |
| `xfcePanelPssKb` | {'int': 2549} |
| `xvfbPssKb` | {'int': 2549} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 630} |
| `kind` | {'str': 630} |
| `source` | {'str': 630} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2549 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
