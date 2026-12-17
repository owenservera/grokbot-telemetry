# sandbox_telemetry_parse — 2026-12-17 17:47:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4978646 lines=10809
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4854 |
| `process_role_sample` | 4854 |
| `store_fuse_start` | 1091 |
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
| `chromeBrowserPssKb` | {'int': 4854} |
| `chromeGpuPssKb` | {'int': 4854} |
| `chromeOtherPssKb` | {'int': 4854} |
| `chromeProcesses` | {'int': 4854} |
| `chromeProfiles` | {'int': 4854} |
| `chromeRendererMaxPssKb` | {'int': 4854} |
| `chromeRendererPssKb` | {'int': 4854} |
| `chromeRenderers` | {'int': 4854} |
| `chromeTabs` | {'int': 4854} |
| `chromeTabsProbedProfiles` | {'int': 4854} |
| `chromeUtilityPssKb` | {'int': 4854} |
| `desktopPssKb` | {'int': 4854} |
| `hostPssKb` | {'int': 4854} |
| `kind` | {'str': 4854} |
| `memAvailableKb` | {'int': 4854} |
| `memTotalKb` | {'int': 4854} |
| `otherPssKb` | {'int': 4854} |
| `processes` | {'int': 4854} |
| `pssFallbackProcesses` | {'int': 4854} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4854} |
| `boundedLogPssKb` | {'int': 4854} |
| `boxNodeOtherPssKb` | {'int': 4854} |
| `cookiePersistPssKb` | {'int': 4854} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4854} |
| `execDaemonWindowProcesses` | {'int': 4854} |
| `execDaemonWindowPssKb` | {'int': 4854} |
| `kind` | {'str': 4854} |
| `playwrightServerPssKb` | {'int': 4854} |
| `playwrightWorkerPssKb` | {'int': 4854} |
| `sandHostPssKb` | {'int': 4854} |
| `sessionSyncPssKb` | {'int': 4854} |
| `supervisorPssKb` | {'int': 4854} |
| `uaGovernorPssKb` | {'int': 4854} |
| `unrecognizedNodeProcesses` | {'int': 4854} |
| `unrecognizedNodePssKb` | {'int': 4854} |
| `webBotAuthPssKb` | {'int': 4854} |
| `windowRouterPssKb` | {'int': 4854} |
| `xfcePanelPssKb` | {'int': 4854} |
| `xvfbPssKb` | {'int': 4854} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1091} |
| `kind` | {'str': 1091} |
| `source` | {'str': 1091} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4854 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
