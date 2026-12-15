# sandbox_telemetry_parse — 2026-12-15 20:29:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2930854 lines=6426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2858 |
| `process_role_sample` | 2858 |
| `store_fuse_start` | 700 |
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
| `chromeBrowserPssKb` | {'int': 2858} |
| `chromeGpuPssKb` | {'int': 2858} |
| `chromeOtherPssKb` | {'int': 2858} |
| `chromeProcesses` | {'int': 2858} |
| `chromeProfiles` | {'int': 2858} |
| `chromeRendererMaxPssKb` | {'int': 2858} |
| `chromeRendererPssKb` | {'int': 2858} |
| `chromeRenderers` | {'int': 2858} |
| `chromeTabs` | {'int': 2858} |
| `chromeTabsProbedProfiles` | {'int': 2858} |
| `chromeUtilityPssKb` | {'int': 2858} |
| `desktopPssKb` | {'int': 2858} |
| `hostPssKb` | {'int': 2858} |
| `kind` | {'str': 2858} |
| `memAvailableKb` | {'int': 2858} |
| `memTotalKb` | {'int': 2858} |
| `otherPssKb` | {'int': 2858} |
| `processes` | {'int': 2858} |
| `pssFallbackProcesses` | {'int': 2858} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2858} |
| `boundedLogPssKb` | {'int': 2858} |
| `boxNodeOtherPssKb` | {'int': 2858} |
| `cookiePersistPssKb` | {'int': 2858} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2858} |
| `execDaemonWindowProcesses` | {'int': 2858} |
| `execDaemonWindowPssKb` | {'int': 2858} |
| `kind` | {'str': 2858} |
| `playwrightServerPssKb` | {'int': 2858} |
| `playwrightWorkerPssKb` | {'int': 2858} |
| `sandHostPssKb` | {'int': 2858} |
| `sessionSyncPssKb` | {'int': 2858} |
| `supervisorPssKb` | {'int': 2858} |
| `uaGovernorPssKb` | {'int': 2858} |
| `unrecognizedNodeProcesses` | {'int': 2858} |
| `unrecognizedNodePssKb` | {'int': 2858} |
| `webBotAuthPssKb` | {'int': 2858} |
| `windowRouterPssKb` | {'int': 2858} |
| `xfcePanelPssKb` | {'int': 2858} |
| `xvfbPssKb` | {'int': 2858} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 700} |
| `kind` | {'str': 700} |
| `source` | {'str': 700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2858 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
