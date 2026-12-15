# sandbox_telemetry_parse — 2026-12-15 21:57:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3009188 lines=6586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2935 |
| `process_role_sample` | 2935 |
| `store_fuse_start` | 706 |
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
| `chromeBrowserPssKb` | {'int': 2935} |
| `chromeGpuPssKb` | {'int': 2935} |
| `chromeOtherPssKb` | {'int': 2935} |
| `chromeProcesses` | {'int': 2935} |
| `chromeProfiles` | {'int': 2935} |
| `chromeRendererMaxPssKb` | {'int': 2935} |
| `chromeRendererPssKb` | {'int': 2935} |
| `chromeRenderers` | {'int': 2935} |
| `chromeTabs` | {'int': 2935} |
| `chromeTabsProbedProfiles` | {'int': 2935} |
| `chromeUtilityPssKb` | {'int': 2935} |
| `desktopPssKb` | {'int': 2935} |
| `hostPssKb` | {'int': 2935} |
| `kind` | {'str': 2935} |
| `memAvailableKb` | {'int': 2935} |
| `memTotalKb` | {'int': 2935} |
| `otherPssKb` | {'int': 2935} |
| `processes` | {'int': 2935} |
| `pssFallbackProcesses` | {'int': 2935} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2935} |
| `boundedLogPssKb` | {'int': 2935} |
| `boxNodeOtherPssKb` | {'int': 2935} |
| `cookiePersistPssKb` | {'int': 2935} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2935} |
| `execDaemonWindowProcesses` | {'int': 2935} |
| `execDaemonWindowPssKb` | {'int': 2935} |
| `kind` | {'str': 2935} |
| `playwrightServerPssKb` | {'int': 2935} |
| `playwrightWorkerPssKb` | {'int': 2935} |
| `sandHostPssKb` | {'int': 2935} |
| `sessionSyncPssKb` | {'int': 2935} |
| `supervisorPssKb` | {'int': 2935} |
| `uaGovernorPssKb` | {'int': 2935} |
| `unrecognizedNodeProcesses` | {'int': 2935} |
| `unrecognizedNodePssKb` | {'int': 2935} |
| `webBotAuthPssKb` | {'int': 2935} |
| `windowRouterPssKb` | {'int': 2935} |
| `xfcePanelPssKb` | {'int': 2935} |
| `xvfbPssKb` | {'int': 2935} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 706} |
| `kind` | {'str': 706} |
| `source` | {'str': 706} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2935 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
