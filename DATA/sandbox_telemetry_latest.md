# sandbox_telemetry_parse — 2026-12-22 00:33:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7066968 lines=15322
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6896 |
| `process_role_sample` | 6896 |
| `store_fuse_start` | 1518 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6896} |
| `chromeGpuPssKb` | {'int': 6896} |
| `chromeOtherPssKb` | {'int': 6896} |
| `chromeProcesses` | {'int': 6896} |
| `chromeProfiles` | {'int': 6896} |
| `chromeRendererMaxPssKb` | {'int': 6896} |
| `chromeRendererPssKb` | {'int': 6896} |
| `chromeRenderers` | {'int': 6896} |
| `chromeTabs` | {'int': 6896} |
| `chromeTabsProbedProfiles` | {'int': 6896} |
| `chromeUtilityPssKb` | {'int': 6896} |
| `desktopPssKb` | {'int': 6896} |
| `hostPssKb` | {'int': 6896} |
| `kind` | {'str': 6896} |
| `memAvailableKb` | {'int': 6896} |
| `memTotalKb` | {'int': 6896} |
| `otherPssKb` | {'int': 6896} |
| `processes` | {'int': 6896} |
| `pssFallbackProcesses` | {'int': 6896} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6896} |
| `boundedLogPssKb` | {'int': 6896} |
| `boxNodeOtherPssKb` | {'int': 6896} |
| `cookiePersistPssKb` | {'int': 6896} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6896} |
| `execDaemonWindowProcesses` | {'int': 6896} |
| `execDaemonWindowPssKb` | {'int': 6896} |
| `kind` | {'str': 6896} |
| `playwrightServerPssKb` | {'int': 6896} |
| `playwrightWorkerPssKb` | {'int': 6896} |
| `sandHostPssKb` | {'int': 6896} |
| `sessionSyncPssKb` | {'int': 6896} |
| `supervisorPssKb` | {'int': 6896} |
| `uaGovernorPssKb` | {'int': 6896} |
| `unrecognizedNodeProcesses` | {'int': 6896} |
| `unrecognizedNodePssKb` | {'int': 6896} |
| `webBotAuthPssKb` | {'int': 6896} |
| `windowRouterPssKb` | {'int': 6896} |
| `xfcePanelPssKb` | {'int': 6896} |
| `xvfbPssKb` | {'int': 6896} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1518} |
| `kind` | {'str': 1518} |
| `source` | {'str': 1518} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6896 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
