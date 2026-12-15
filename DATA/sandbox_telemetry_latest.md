# sandbox_telemetry_parse — 2026-12-15 05:27:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2289822 lines=5027
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2235 |
| `process_role_sample` | 2235 |
| `store_fuse_start` | 549 |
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
| `chromeBrowserPssKb` | {'int': 2235} |
| `chromeGpuPssKb` | {'int': 2235} |
| `chromeOtherPssKb` | {'int': 2235} |
| `chromeProcesses` | {'int': 2235} |
| `chromeProfiles` | {'int': 2235} |
| `chromeRendererMaxPssKb` | {'int': 2235} |
| `chromeRendererPssKb` | {'int': 2235} |
| `chromeRenderers` | {'int': 2235} |
| `chromeTabs` | {'int': 2235} |
| `chromeTabsProbedProfiles` | {'int': 2235} |
| `chromeUtilityPssKb` | {'int': 2235} |
| `desktopPssKb` | {'int': 2235} |
| `hostPssKb` | {'int': 2235} |
| `kind` | {'str': 2235} |
| `memAvailableKb` | {'int': 2235} |
| `memTotalKb` | {'int': 2235} |
| `otherPssKb` | {'int': 2235} |
| `processes` | {'int': 2235} |
| `pssFallbackProcesses` | {'int': 2235} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2235} |
| `boundedLogPssKb` | {'int': 2235} |
| `boxNodeOtherPssKb` | {'int': 2235} |
| `cookiePersistPssKb` | {'int': 2235} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2235} |
| `execDaemonWindowProcesses` | {'int': 2235} |
| `execDaemonWindowPssKb` | {'int': 2235} |
| `kind` | {'str': 2235} |
| `playwrightServerPssKb` | {'int': 2235} |
| `playwrightWorkerPssKb` | {'int': 2235} |
| `sandHostPssKb` | {'int': 2235} |
| `sessionSyncPssKb` | {'int': 2235} |
| `supervisorPssKb` | {'int': 2235} |
| `uaGovernorPssKb` | {'int': 2235} |
| `unrecognizedNodeProcesses` | {'int': 2235} |
| `unrecognizedNodePssKb` | {'int': 2235} |
| `webBotAuthPssKb` | {'int': 2235} |
| `windowRouterPssKb` | {'int': 2235} |
| `xfcePanelPssKb` | {'int': 2235} |
| `xvfbPssKb` | {'int': 2235} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 549} |
| `kind` | {'str': 549} |
| `source` | {'str': 549} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2235 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
