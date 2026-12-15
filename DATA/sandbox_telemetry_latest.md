# sandbox_telemetry_parse — 2026-12-15 07:15:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2363909 lines=5189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2307 |
| `process_role_sample` | 2307 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2307} |
| `chromeGpuPssKb` | {'int': 2307} |
| `chromeOtherPssKb` | {'int': 2307} |
| `chromeProcesses` | {'int': 2307} |
| `chromeProfiles` | {'int': 2307} |
| `chromeRendererMaxPssKb` | {'int': 2307} |
| `chromeRendererPssKb` | {'int': 2307} |
| `chromeRenderers` | {'int': 2307} |
| `chromeTabs` | {'int': 2307} |
| `chromeTabsProbedProfiles` | {'int': 2307} |
| `chromeUtilityPssKb` | {'int': 2307} |
| `desktopPssKb` | {'int': 2307} |
| `hostPssKb` | {'int': 2307} |
| `kind` | {'str': 2307} |
| `memAvailableKb` | {'int': 2307} |
| `memTotalKb` | {'int': 2307} |
| `otherPssKb` | {'int': 2307} |
| `processes` | {'int': 2307} |
| `pssFallbackProcesses` | {'int': 2307} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2307} |
| `boundedLogPssKb` | {'int': 2307} |
| `boxNodeOtherPssKb` | {'int': 2307} |
| `cookiePersistPssKb` | {'int': 2307} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2307} |
| `execDaemonWindowProcesses` | {'int': 2307} |
| `execDaemonWindowPssKb` | {'int': 2307} |
| `kind` | {'str': 2307} |
| `playwrightServerPssKb` | {'int': 2307} |
| `playwrightWorkerPssKb` | {'int': 2307} |
| `sandHostPssKb` | {'int': 2307} |
| `sessionSyncPssKb` | {'int': 2307} |
| `supervisorPssKb` | {'int': 2307} |
| `uaGovernorPssKb` | {'int': 2307} |
| `unrecognizedNodeProcesses` | {'int': 2307} |
| `unrecognizedNodePssKb` | {'int': 2307} |
| `webBotAuthPssKb` | {'int': 2307} |
| `windowRouterPssKb` | {'int': 2307} |
| `xfcePanelPssKb` | {'int': 2307} |
| `xvfbPssKb` | {'int': 2307} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2307 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
