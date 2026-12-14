# sandbox_telemetry_parse — 2026-12-14 20:47:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1911564 lines=4216
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1866 |
| `process_role_sample` | 1866 |
| `store_fuse_start` | 476 |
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
| `chromeBrowserPssKb` | {'int': 1866} |
| `chromeGpuPssKb` | {'int': 1866} |
| `chromeOtherPssKb` | {'int': 1866} |
| `chromeProcesses` | {'int': 1866} |
| `chromeProfiles` | {'int': 1866} |
| `chromeRendererMaxPssKb` | {'int': 1866} |
| `chromeRendererPssKb` | {'int': 1866} |
| `chromeRenderers` | {'int': 1866} |
| `chromeTabs` | {'int': 1866} |
| `chromeTabsProbedProfiles` | {'int': 1866} |
| `chromeUtilityPssKb` | {'int': 1866} |
| `desktopPssKb` | {'int': 1866} |
| `hostPssKb` | {'int': 1866} |
| `kind` | {'str': 1866} |
| `memAvailableKb` | {'int': 1866} |
| `memTotalKb` | {'int': 1866} |
| `otherPssKb` | {'int': 1866} |
| `processes` | {'int': 1866} |
| `pssFallbackProcesses` | {'int': 1866} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1866} |
| `boundedLogPssKb` | {'int': 1866} |
| `boxNodeOtherPssKb` | {'int': 1866} |
| `cookiePersistPssKb` | {'int': 1866} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1866} |
| `execDaemonWindowProcesses` | {'int': 1866} |
| `execDaemonWindowPssKb` | {'int': 1866} |
| `kind` | {'str': 1866} |
| `playwrightServerPssKb` | {'int': 1866} |
| `playwrightWorkerPssKb` | {'int': 1866} |
| `sandHostPssKb` | {'int': 1866} |
| `sessionSyncPssKb` | {'int': 1866} |
| `supervisorPssKb` | {'int': 1866} |
| `uaGovernorPssKb` | {'int': 1866} |
| `unrecognizedNodeProcesses` | {'int': 1866} |
| `unrecognizedNodePssKb` | {'int': 1866} |
| `webBotAuthPssKb` | {'int': 1866} |
| `windowRouterPssKb` | {'int': 1866} |
| `xfcePanelPssKb` | {'int': 1866} |
| `xvfbPssKb` | {'int': 1866} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 476} |
| `kind` | {'str': 476} |
| `source` | {'str': 476} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1866 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
