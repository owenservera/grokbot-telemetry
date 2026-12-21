# sandbox_telemetry_parse — 2026-12-21 19:49:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6857935 lines=14874
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6691 |
| `process_role_sample` | 6691 |
| `store_fuse_start` | 1480 |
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
| `chromeBrowserPssKb` | {'int': 6691} |
| `chromeGpuPssKb` | {'int': 6691} |
| `chromeOtherPssKb` | {'int': 6691} |
| `chromeProcesses` | {'int': 6691} |
| `chromeProfiles` | {'int': 6691} |
| `chromeRendererMaxPssKb` | {'int': 6691} |
| `chromeRendererPssKb` | {'int': 6691} |
| `chromeRenderers` | {'int': 6691} |
| `chromeTabs` | {'int': 6691} |
| `chromeTabsProbedProfiles` | {'int': 6691} |
| `chromeUtilityPssKb` | {'int': 6691} |
| `desktopPssKb` | {'int': 6691} |
| `hostPssKb` | {'int': 6691} |
| `kind` | {'str': 6691} |
| `memAvailableKb` | {'int': 6691} |
| `memTotalKb` | {'int': 6691} |
| `otherPssKb` | {'int': 6691} |
| `processes` | {'int': 6691} |
| `pssFallbackProcesses` | {'int': 6691} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6691} |
| `boundedLogPssKb` | {'int': 6691} |
| `boxNodeOtherPssKb` | {'int': 6691} |
| `cookiePersistPssKb` | {'int': 6691} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6691} |
| `execDaemonWindowProcesses` | {'int': 6691} |
| `execDaemonWindowPssKb` | {'int': 6691} |
| `kind` | {'str': 6691} |
| `playwrightServerPssKb` | {'int': 6691} |
| `playwrightWorkerPssKb` | {'int': 6691} |
| `sandHostPssKb` | {'int': 6691} |
| `sessionSyncPssKb` | {'int': 6691} |
| `supervisorPssKb` | {'int': 6691} |
| `uaGovernorPssKb` | {'int': 6691} |
| `unrecognizedNodeProcesses` | {'int': 6691} |
| `unrecognizedNodePssKb` | {'int': 6691} |
| `webBotAuthPssKb` | {'int': 6691} |
| `windowRouterPssKb` | {'int': 6691} |
| `xfcePanelPssKb` | {'int': 6691} |
| `xvfbPssKb` | {'int': 6691} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6691 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
