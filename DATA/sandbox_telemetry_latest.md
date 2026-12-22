# sandbox_telemetry_parse — 2026-12-22 20:22:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7878401 lines=17089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7686 |
| `process_role_sample` | 7686 |
| `store_fuse_start` | 1705 |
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
| `chromeBrowserPssKb` | {'int': 7686} |
| `chromeGpuPssKb` | {'int': 7686} |
| `chromeOtherPssKb` | {'int': 7686} |
| `chromeProcesses` | {'int': 7686} |
| `chromeProfiles` | {'int': 7686} |
| `chromeRendererMaxPssKb` | {'int': 7686} |
| `chromeRendererPssKb` | {'int': 7686} |
| `chromeRenderers` | {'int': 7686} |
| `chromeTabs` | {'int': 7686} |
| `chromeTabsProbedProfiles` | {'int': 7686} |
| `chromeUtilityPssKb` | {'int': 7686} |
| `desktopPssKb` | {'int': 7686} |
| `hostPssKb` | {'int': 7686} |
| `kind` | {'str': 7686} |
| `memAvailableKb` | {'int': 7686} |
| `memTotalKb` | {'int': 7686} |
| `otherPssKb` | {'int': 7686} |
| `processes` | {'int': 7686} |
| `pssFallbackProcesses` | {'int': 7686} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7686} |
| `boundedLogPssKb` | {'int': 7686} |
| `boxNodeOtherPssKb` | {'int': 7686} |
| `cookiePersistPssKb` | {'int': 7686} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7686} |
| `execDaemonWindowProcesses` | {'int': 7686} |
| `execDaemonWindowPssKb` | {'int': 7686} |
| `kind` | {'str': 7686} |
| `playwrightServerPssKb` | {'int': 7686} |
| `playwrightWorkerPssKb` | {'int': 7686} |
| `sandHostPssKb` | {'int': 7686} |
| `sessionSyncPssKb` | {'int': 7686} |
| `supervisorPssKb` | {'int': 7686} |
| `uaGovernorPssKb` | {'int': 7686} |
| `unrecognizedNodeProcesses` | {'int': 7686} |
| `unrecognizedNodePssKb` | {'int': 7686} |
| `webBotAuthPssKb` | {'int': 7686} |
| `windowRouterPssKb` | {'int': 7686} |
| `xfcePanelPssKb` | {'int': 7686} |
| `xvfbPssKb` | {'int': 7686} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1705} |
| `kind` | {'str': 1705} |
| `source` | {'str': 1705} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7686 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
