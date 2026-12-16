# sandbox_telemetry_parse — 2026-12-16 08:37:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3461965 lines=7570
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3375 |
| `process_role_sample` | 3375 |
| `store_fuse_start` | 810 |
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
| `chromeBrowserPssKb` | {'int': 3375} |
| `chromeGpuPssKb` | {'int': 3375} |
| `chromeOtherPssKb` | {'int': 3375} |
| `chromeProcesses` | {'int': 3375} |
| `chromeProfiles` | {'int': 3375} |
| `chromeRendererMaxPssKb` | {'int': 3375} |
| `chromeRendererPssKb` | {'int': 3375} |
| `chromeRenderers` | {'int': 3375} |
| `chromeTabs` | {'int': 3375} |
| `chromeTabsProbedProfiles` | {'int': 3375} |
| `chromeUtilityPssKb` | {'int': 3375} |
| `desktopPssKb` | {'int': 3375} |
| `hostPssKb` | {'int': 3375} |
| `kind` | {'str': 3375} |
| `memAvailableKb` | {'int': 3375} |
| `memTotalKb` | {'int': 3375} |
| `otherPssKb` | {'int': 3375} |
| `processes` | {'int': 3375} |
| `pssFallbackProcesses` | {'int': 3375} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3375} |
| `boundedLogPssKb` | {'int': 3375} |
| `boxNodeOtherPssKb` | {'int': 3375} |
| `cookiePersistPssKb` | {'int': 3375} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3375} |
| `execDaemonWindowProcesses` | {'int': 3375} |
| `execDaemonWindowPssKb` | {'int': 3375} |
| `kind` | {'str': 3375} |
| `playwrightServerPssKb` | {'int': 3375} |
| `playwrightWorkerPssKb` | {'int': 3375} |
| `sandHostPssKb` | {'int': 3375} |
| `sessionSyncPssKb` | {'int': 3375} |
| `supervisorPssKb` | {'int': 3375} |
| `uaGovernorPssKb` | {'int': 3375} |
| `unrecognizedNodeProcesses` | {'int': 3375} |
| `unrecognizedNodePssKb` | {'int': 3375} |
| `webBotAuthPssKb` | {'int': 3375} |
| `windowRouterPssKb` | {'int': 3375} |
| `xfcePanelPssKb` | {'int': 3375} |
| `xvfbPssKb` | {'int': 3375} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 810} |
| `kind` | {'str': 810} |
| `source` | {'str': 810} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3375 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
