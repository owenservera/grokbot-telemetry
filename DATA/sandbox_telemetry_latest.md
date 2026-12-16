# sandbox_telemetry_parse — 2026-12-16 18:50:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3913801 lines=8530
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3816 |
| `process_role_sample` | 3816 |
| `store_fuse_start` | 888 |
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
| `chromeBrowserPssKb` | {'int': 3816} |
| `chromeGpuPssKb` | {'int': 3816} |
| `chromeOtherPssKb` | {'int': 3816} |
| `chromeProcesses` | {'int': 3816} |
| `chromeProfiles` | {'int': 3816} |
| `chromeRendererMaxPssKb` | {'int': 3816} |
| `chromeRendererPssKb` | {'int': 3816} |
| `chromeRenderers` | {'int': 3816} |
| `chromeTabs` | {'int': 3816} |
| `chromeTabsProbedProfiles` | {'int': 3816} |
| `chromeUtilityPssKb` | {'int': 3816} |
| `desktopPssKb` | {'int': 3816} |
| `hostPssKb` | {'int': 3816} |
| `kind` | {'str': 3816} |
| `memAvailableKb` | {'int': 3816} |
| `memTotalKb` | {'int': 3816} |
| `otherPssKb` | {'int': 3816} |
| `processes` | {'int': 3816} |
| `pssFallbackProcesses` | {'int': 3816} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3816} |
| `boundedLogPssKb` | {'int': 3816} |
| `boxNodeOtherPssKb` | {'int': 3816} |
| `cookiePersistPssKb` | {'int': 3816} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3816} |
| `execDaemonWindowProcesses` | {'int': 3816} |
| `execDaemonWindowPssKb` | {'int': 3816} |
| `kind` | {'str': 3816} |
| `playwrightServerPssKb` | {'int': 3816} |
| `playwrightWorkerPssKb` | {'int': 3816} |
| `sandHostPssKb` | {'int': 3816} |
| `sessionSyncPssKb` | {'int': 3816} |
| `supervisorPssKb` | {'int': 3816} |
| `uaGovernorPssKb` | {'int': 3816} |
| `unrecognizedNodeProcesses` | {'int': 3816} |
| `unrecognizedNodePssKb` | {'int': 3816} |
| `webBotAuthPssKb` | {'int': 3816} |
| `windowRouterPssKb` | {'int': 3816} |
| `xfcePanelPssKb` | {'int': 3816} |
| `xvfbPssKb` | {'int': 3816} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 888} |
| `kind` | {'str': 888} |
| `source` | {'str': 888} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3816 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
