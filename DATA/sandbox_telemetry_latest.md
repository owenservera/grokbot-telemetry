# sandbox_telemetry_parse — 2026-12-17 06:13:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4444186 lines=9665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4333 |
| `process_role_sample` | 4333 |
| `store_fuse_start` | 989 |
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
| `chromeBrowserPssKb` | {'int': 4333} |
| `chromeGpuPssKb` | {'int': 4333} |
| `chromeOtherPssKb` | {'int': 4333} |
| `chromeProcesses` | {'int': 4333} |
| `chromeProfiles` | {'int': 4333} |
| `chromeRendererMaxPssKb` | {'int': 4333} |
| `chromeRendererPssKb` | {'int': 4333} |
| `chromeRenderers` | {'int': 4333} |
| `chromeTabs` | {'int': 4333} |
| `chromeTabsProbedProfiles` | {'int': 4333} |
| `chromeUtilityPssKb` | {'int': 4333} |
| `desktopPssKb` | {'int': 4333} |
| `hostPssKb` | {'int': 4333} |
| `kind` | {'str': 4333} |
| `memAvailableKb` | {'int': 4333} |
| `memTotalKb` | {'int': 4333} |
| `otherPssKb` | {'int': 4333} |
| `processes` | {'int': 4333} |
| `pssFallbackProcesses` | {'int': 4333} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4333} |
| `boundedLogPssKb` | {'int': 4333} |
| `boxNodeOtherPssKb` | {'int': 4333} |
| `cookiePersistPssKb` | {'int': 4333} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4333} |
| `execDaemonWindowProcesses` | {'int': 4333} |
| `execDaemonWindowPssKb` | {'int': 4333} |
| `kind` | {'str': 4333} |
| `playwrightServerPssKb` | {'int': 4333} |
| `playwrightWorkerPssKb` | {'int': 4333} |
| `sandHostPssKb` | {'int': 4333} |
| `sessionSyncPssKb` | {'int': 4333} |
| `supervisorPssKb` | {'int': 4333} |
| `uaGovernorPssKb` | {'int': 4333} |
| `unrecognizedNodeProcesses` | {'int': 4333} |
| `unrecognizedNodePssKb` | {'int': 4333} |
| `webBotAuthPssKb` | {'int': 4333} |
| `windowRouterPssKb` | {'int': 4333} |
| `xfcePanelPssKb` | {'int': 4333} |
| `xvfbPssKb` | {'int': 4333} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 989} |
| `kind` | {'str': 989} |
| `source` | {'str': 989} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4333 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
