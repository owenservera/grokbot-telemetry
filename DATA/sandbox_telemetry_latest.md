# sandbox_telemetry_parse — 2026-12-15 17:20:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2790202 lines=6124
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2721 |
| `process_role_sample` | 2721 |
| `store_fuse_start` | 672 |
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
| `chromeBrowserPssKb` | {'int': 2721} |
| `chromeGpuPssKb` | {'int': 2721} |
| `chromeOtherPssKb` | {'int': 2721} |
| `chromeProcesses` | {'int': 2721} |
| `chromeProfiles` | {'int': 2721} |
| `chromeRendererMaxPssKb` | {'int': 2721} |
| `chromeRendererPssKb` | {'int': 2721} |
| `chromeRenderers` | {'int': 2721} |
| `chromeTabs` | {'int': 2721} |
| `chromeTabsProbedProfiles` | {'int': 2721} |
| `chromeUtilityPssKb` | {'int': 2721} |
| `desktopPssKb` | {'int': 2721} |
| `hostPssKb` | {'int': 2721} |
| `kind` | {'str': 2721} |
| `memAvailableKb` | {'int': 2721} |
| `memTotalKb` | {'int': 2721} |
| `otherPssKb` | {'int': 2721} |
| `processes` | {'int': 2721} |
| `pssFallbackProcesses` | {'int': 2721} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2721} |
| `boundedLogPssKb` | {'int': 2721} |
| `boxNodeOtherPssKb` | {'int': 2721} |
| `cookiePersistPssKb` | {'int': 2721} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2721} |
| `execDaemonWindowProcesses` | {'int': 2721} |
| `execDaemonWindowPssKb` | {'int': 2721} |
| `kind` | {'str': 2721} |
| `playwrightServerPssKb` | {'int': 2721} |
| `playwrightWorkerPssKb` | {'int': 2721} |
| `sandHostPssKb` | {'int': 2721} |
| `sessionSyncPssKb` | {'int': 2721} |
| `supervisorPssKb` | {'int': 2721} |
| `uaGovernorPssKb` | {'int': 2721} |
| `unrecognizedNodeProcesses` | {'int': 2721} |
| `unrecognizedNodePssKb` | {'int': 2721} |
| `webBotAuthPssKb` | {'int': 2721} |
| `windowRouterPssKb` | {'int': 2721} |
| `xfcePanelPssKb` | {'int': 2721} |
| `xvfbPssKb` | {'int': 2721} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 672} |
| `kind` | {'str': 672} |
| `source` | {'str': 672} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2721 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
