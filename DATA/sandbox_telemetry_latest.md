# sandbox_telemetry_parse — 2026-12-16 05:53:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3336849 lines=7303
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3253 |
| `process_role_sample` | 3253 |
| `store_fuse_start` | 787 |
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
| `chromeBrowserPssKb` | {'int': 3253} |
| `chromeGpuPssKb` | {'int': 3253} |
| `chromeOtherPssKb` | {'int': 3253} |
| `chromeProcesses` | {'int': 3253} |
| `chromeProfiles` | {'int': 3253} |
| `chromeRendererMaxPssKb` | {'int': 3253} |
| `chromeRendererPssKb` | {'int': 3253} |
| `chromeRenderers` | {'int': 3253} |
| `chromeTabs` | {'int': 3253} |
| `chromeTabsProbedProfiles` | {'int': 3253} |
| `chromeUtilityPssKb` | {'int': 3253} |
| `desktopPssKb` | {'int': 3253} |
| `hostPssKb` | {'int': 3253} |
| `kind` | {'str': 3253} |
| `memAvailableKb` | {'int': 3253} |
| `memTotalKb` | {'int': 3253} |
| `otherPssKb` | {'int': 3253} |
| `processes` | {'int': 3253} |
| `pssFallbackProcesses` | {'int': 3253} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3253} |
| `boundedLogPssKb` | {'int': 3253} |
| `boxNodeOtherPssKb` | {'int': 3253} |
| `cookiePersistPssKb` | {'int': 3253} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3253} |
| `execDaemonWindowProcesses` | {'int': 3253} |
| `execDaemonWindowPssKb` | {'int': 3253} |
| `kind` | {'str': 3253} |
| `playwrightServerPssKb` | {'int': 3253} |
| `playwrightWorkerPssKb` | {'int': 3253} |
| `sandHostPssKb` | {'int': 3253} |
| `sessionSyncPssKb` | {'int': 3253} |
| `supervisorPssKb` | {'int': 3253} |
| `uaGovernorPssKb` | {'int': 3253} |
| `unrecognizedNodeProcesses` | {'int': 3253} |
| `unrecognizedNodePssKb` | {'int': 3253} |
| `webBotAuthPssKb` | {'int': 3253} |
| `windowRouterPssKb` | {'int': 3253} |
| `xfcePanelPssKb` | {'int': 3253} |
| `xvfbPssKb` | {'int': 3253} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 787} |
| `kind` | {'str': 787} |
| `source` | {'str': 787} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3253 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
