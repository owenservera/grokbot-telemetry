# sandbox_telemetry_parse — 2026-12-21 21:03:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6915868 lines=14996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6748 |
| `process_role_sample` | 6748 |
| `store_fuse_start` | 1488 |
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
| `chromeBrowserPssKb` | {'int': 6748} |
| `chromeGpuPssKb` | {'int': 6748} |
| `chromeOtherPssKb` | {'int': 6748} |
| `chromeProcesses` | {'int': 6748} |
| `chromeProfiles` | {'int': 6748} |
| `chromeRendererMaxPssKb` | {'int': 6748} |
| `chromeRendererPssKb` | {'int': 6748} |
| `chromeRenderers` | {'int': 6748} |
| `chromeTabs` | {'int': 6748} |
| `chromeTabsProbedProfiles` | {'int': 6748} |
| `chromeUtilityPssKb` | {'int': 6748} |
| `desktopPssKb` | {'int': 6748} |
| `hostPssKb` | {'int': 6748} |
| `kind` | {'str': 6748} |
| `memAvailableKb` | {'int': 6748} |
| `memTotalKb` | {'int': 6748} |
| `otherPssKb` | {'int': 6748} |
| `processes` | {'int': 6748} |
| `pssFallbackProcesses` | {'int': 6748} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6748} |
| `boundedLogPssKb` | {'int': 6748} |
| `boxNodeOtherPssKb` | {'int': 6748} |
| `cookiePersistPssKb` | {'int': 6748} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6748} |
| `execDaemonWindowProcesses` | {'int': 6748} |
| `execDaemonWindowPssKb` | {'int': 6748} |
| `kind` | {'str': 6748} |
| `playwrightServerPssKb` | {'int': 6748} |
| `playwrightWorkerPssKb` | {'int': 6748} |
| `sandHostPssKb` | {'int': 6748} |
| `sessionSyncPssKb` | {'int': 6748} |
| `supervisorPssKb` | {'int': 6748} |
| `uaGovernorPssKb` | {'int': 6748} |
| `unrecognizedNodeProcesses` | {'int': 6748} |
| `unrecognizedNodePssKb` | {'int': 6748} |
| `webBotAuthPssKb` | {'int': 6748} |
| `windowRouterPssKb` | {'int': 6748} |
| `xfcePanelPssKb` | {'int': 6748} |
| `xvfbPssKb` | {'int': 6748} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1488} |
| `kind` | {'str': 1488} |
| `source` | {'str': 1488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6748 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
