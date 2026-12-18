# sandbox_telemetry_parse — 2026-12-19 00:17:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6280642 lines=13631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6126 |
| `process_role_sample` | 6126 |
| `store_fuse_start` | 1369 |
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
| `chromeBrowserPssKb` | {'int': 6126} |
| `chromeGpuPssKb` | {'int': 6126} |
| `chromeOtherPssKb` | {'int': 6126} |
| `chromeProcesses` | {'int': 6126} |
| `chromeProfiles` | {'int': 6126} |
| `chromeRendererMaxPssKb` | {'int': 6126} |
| `chromeRendererPssKb` | {'int': 6126} |
| `chromeRenderers` | {'int': 6126} |
| `chromeTabs` | {'int': 6126} |
| `chromeTabsProbedProfiles` | {'int': 6126} |
| `chromeUtilityPssKb` | {'int': 6126} |
| `desktopPssKb` | {'int': 6126} |
| `hostPssKb` | {'int': 6126} |
| `kind` | {'str': 6126} |
| `memAvailableKb` | {'int': 6126} |
| `memTotalKb` | {'int': 6126} |
| `otherPssKb` | {'int': 6126} |
| `processes` | {'int': 6126} |
| `pssFallbackProcesses` | {'int': 6126} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6126} |
| `boundedLogPssKb` | {'int': 6126} |
| `boxNodeOtherPssKb` | {'int': 6126} |
| `cookiePersistPssKb` | {'int': 6126} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6126} |
| `execDaemonWindowProcesses` | {'int': 6126} |
| `execDaemonWindowPssKb` | {'int': 6126} |
| `kind` | {'str': 6126} |
| `playwrightServerPssKb` | {'int': 6126} |
| `playwrightWorkerPssKb` | {'int': 6126} |
| `sandHostPssKb` | {'int': 6126} |
| `sessionSyncPssKb` | {'int': 6126} |
| `supervisorPssKb` | {'int': 6126} |
| `uaGovernorPssKb` | {'int': 6126} |
| `unrecognizedNodeProcesses` | {'int': 6126} |
| `unrecognizedNodePssKb` | {'int': 6126} |
| `webBotAuthPssKb` | {'int': 6126} |
| `windowRouterPssKb` | {'int': 6126} |
| `xfcePanelPssKb` | {'int': 6126} |
| `xvfbPssKb` | {'int': 6126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1369} |
| `kind` | {'str': 1369} |
| `source` | {'str': 1369} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6126 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
