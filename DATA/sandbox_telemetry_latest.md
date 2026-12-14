# sandbox_telemetry_parse — 2026-12-14 17:41:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1789804 lines=3946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1748 |
| `process_role_sample` | 1748 |
| `store_fuse_start` | 442 |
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
| `chromeBrowserPssKb` | {'int': 1748} |
| `chromeGpuPssKb` | {'int': 1748} |
| `chromeOtherPssKb` | {'int': 1748} |
| `chromeProcesses` | {'int': 1748} |
| `chromeProfiles` | {'int': 1748} |
| `chromeRendererMaxPssKb` | {'int': 1748} |
| `chromeRendererPssKb` | {'int': 1748} |
| `chromeRenderers` | {'int': 1748} |
| `chromeTabs` | {'int': 1748} |
| `chromeTabsProbedProfiles` | {'int': 1748} |
| `chromeUtilityPssKb` | {'int': 1748} |
| `desktopPssKb` | {'int': 1748} |
| `hostPssKb` | {'int': 1748} |
| `kind` | {'str': 1748} |
| `memAvailableKb` | {'int': 1748} |
| `memTotalKb` | {'int': 1748} |
| `otherPssKb` | {'int': 1748} |
| `processes` | {'int': 1748} |
| `pssFallbackProcesses` | {'int': 1748} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1748} |
| `boundedLogPssKb` | {'int': 1748} |
| `boxNodeOtherPssKb` | {'int': 1748} |
| `cookiePersistPssKb` | {'int': 1748} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1748} |
| `execDaemonWindowProcesses` | {'int': 1748} |
| `execDaemonWindowPssKb` | {'int': 1748} |
| `kind` | {'str': 1748} |
| `playwrightServerPssKb` | {'int': 1748} |
| `playwrightWorkerPssKb` | {'int': 1748} |
| `sandHostPssKb` | {'int': 1748} |
| `sessionSyncPssKb` | {'int': 1748} |
| `supervisorPssKb` | {'int': 1748} |
| `uaGovernorPssKb` | {'int': 1748} |
| `unrecognizedNodeProcesses` | {'int': 1748} |
| `unrecognizedNodePssKb` | {'int': 1748} |
| `webBotAuthPssKb` | {'int': 1748} |
| `windowRouterPssKb` | {'int': 1748} |
| `xfcePanelPssKb` | {'int': 1748} |
| `xvfbPssKb` | {'int': 1748} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 442} |
| `kind` | {'str': 442} |
| `source` | {'str': 442} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1748 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
